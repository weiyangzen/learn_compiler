# Research: sources/gcc/gcc/config/pa/pa-opts.h

## Purpose
This header defines the PA backend's processor scheduling enum. It is a compact option-contract file used to identify which HPPA processor variant the compiler should schedule for.

## Important APIs/data structures
- `enum processor_type` with members `PROCESSOR_700`, `PROCESSOR_7100`, `PROCESSOR_7100LC`, `PROCESSOR_7200`, `PROCESSOR_7300`, and `PROCESSOR_8000`.

## Control flow
No executable control flow is present. The enum is consumed by option parsing and backend scheduling decisions elsewhere in the PA target.

## Dependencies
- Depends on other PA target code to store and interpret the enum values.
- Has no internal includes and serves as a leaf declaration file.

## Integration points
- Provides a stable type for PA option handling and scheduler selection.
- Likely pairs with generated option code and PA backend tuning logic outside this subset.

## Risks
- Although small, renumbering or removing enum members would affect option parsing and scheduler dispatch in other files.

## Test/build signals
- Compilation signal is enough for this file itself.
- Functional signals would come from `-march`/`-mtune` style option tests verifying the intended processor enum is selected.
