# Research: sources/gcc/gcc/m2/gm2-gcc/m2top.def

## Purpose
`m2top.def` is the Modula-2 definition module for the top-level context shim in `m2top.cc`.

## Important APIs/data structures
- Exposes:
  - `SetFlagUnitAtATime (b: BOOLEAN)`
  - `StartGlobalContext`
  - `EndGlobalContext`
- No data types beyond primitive boolean use are declared.

## Control flow
- This file is declarative only.
- It models a top-level lifecycle API even though the current implementation behind two of the calls is empty.

## Dependencies
- Depends on the foreign binding to `m2top.cc`.

## Integration points
- Lets Modula-2 code coordinate frontend-global setup/teardown and backend compilation mode flags through a narrow C boundary.

## Risks
- The declarative API suggests more behavior than the current implementation provides.
- `FinishBackend` exists in `m2top.cc` but is not exposed here, so the Modula-2-facing contract is intentionally narrower than the C++ implementation.

## Test/build signals
- Build signal is successful Modula-2 import and linkage.
- Runtime signal is mainly whether `SetFlagUnitAtATime` changes compilation behavior as intended.
