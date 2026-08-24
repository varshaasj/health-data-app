# Patient Nutrition Verification

A patient-safety system for a non-profit children's hospital in Pittsburgh,
built to stop one specific thing from happening:

> **A patient receiving nutrition prepared for someone else.**

Misadministration is a reportable safety incident, not a paperwork problem. The
hospital was preventing it with a paper log.

---

## What it does

A nurse scans a container's QR code and the patient's account number. Before
administration is allowed, five checks run:

1. **Does the container still exist**, or has it already been discarded
2. **Does the patient exist**
3. **Is the visit active**, or has the patient been discharged
4. **Is this container assigned to this patient** — the check the whole system exists for
5. **Has it expired**

Three outcomes, each with its own screen: success, wrong patient, expired. The
nurse never has to interpret a result, and the failure states are as explicit as
the success state.

## Data model

| Model | What it holds |
|---|---|
| `Patient` | the patient record |
| `Visit` | admission and discharge dates, account number. A discharged visit fails verification |
| `Bottle` | collection date, storage location, administration date, expiration date, active flag |
| `Verification` | not a table. A plain `ActiveModel` object that runs the assignment match and the expiry check |

`Verification` being a table-less model is deliberate: a verification is an
event that either passes or fails, not a record to be edited later.

Container QR codes are 16-character encoded IDs, validated on length before any
lookup, so a scan of the wrong kind of barcode fails at the door rather than in
the database.

## Authorisation

Three roles, enforced with CanCanCan:

- **admin** — full management
- **nurse** — may edit, update and discard containers, and open a visit
- **everyone else** — read-only

Nurses can act on containers because they handle them. They cannot create or
delete patients, because that is not their job and the blast radius of a mistake
there is much larger.

## Stack

Ruby on Rails, PostgreSQL, CanCanCan.

---

Built for 67-373 Software Design and Development at Carnegie Mellon, by a team,
and deployed for real use at the hospital with real patient records. This
repository preserves the full commit history from the original team repository.
