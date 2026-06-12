# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-27.c

## Purpose
Negative version of the C11 extension tests: with `-pedantic-errors`, non-`__extension__` `_BitInt` and `wb` uses must become hard errors.

## Important APIs/Data Structures
Same declaration and preprocessor patterns as `bitint-26.c`, but every flagged construct carries a `dg-error`.

## Control Flow
No executable code; all semantics are checked during parsing and preprocessing.

## Dependencies
Requires `bitint` and `-std=c11 -pedantic-errors`.

## Integration Points
Exercises pedantic escalation from warnings to errors for unsupported standard-mode constructs.

## Risks
If GCC accidentally downgrades these diagnostics, strict-mode users lose enforcement of the standard boundary.

## Test/Build Signals
Compile-only negative signal via the required errors.
