# Research: sources/gcc/gcc/testsuite/gm2/switches/pedantic-params/fail/arrayofchar.def

## Purpose
This definition module is a negative pedantic-parameter testcase centered on `ARRAY OF CHAR` procedure parameters. It declares a small file-output API so the compiler can validate whether open-array formals are accepted under the strict mode being tested.

## Important APIs/Data Structures
- Imports `File` from `FIO`.
- Procedures `Write (f: File; str: ARRAY OF CHAR)` and `WriteLn (f: File)`.
- The key surface is the `ARRAY OF CHAR` formal parameter on `Write`.

## Control Flow
- No local execution flow.
- The compiler resolves `FIO.File`, checks parameter legality, and emits or rejects the interface based on pedantic rules.

## Dependencies
- Depends on the standard `FIO` module for the `File` type.
- Used by the GNU Modula-2 pedantic-parameter tests.

## Integration Points
- Represents a realistic library-style signature rather than a synthetic single-procedure toy, making it a stronger parser/type-check regression detector.
- The open-array character parameter is the explicit integration point with the switch under test.

## Risks
- Because `ARRAY OF CHAR` is common in library APIs, incorrect pedantic behavior here could have wide compatibility consequences.
- The test depends on `FIO` being resolvable in the harness environment.

## Test/Build Signals
- Directory `pedantic-params/fail` means the harness expects this signature form to be rejected or diagnosed.
- Successful standalone parsing would be a regression for this specific test lane.
