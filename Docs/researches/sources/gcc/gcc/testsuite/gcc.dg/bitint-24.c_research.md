# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-24.c

## Purpose
Checks that `_BitInt` and `wb` literals are accepted as GCC extensions in plain C11 mode when pedantic diagnostics are not requested.

## Important APIs/Data Structures
Global declarations and preprocessor uses identical to `bitint-22.c`, but built under `-std=c11`.

## Control Flow
No runtime code; success is silent acceptance of extension syntax.

## Dependencies
Requires the `bitint` target and `-std=c11`.

## Integration Points
Exercises extension-mode parsing for `_BitInt` and literal suffixes outside C23.

## Risks
If the frontend tightens standard-mode gating too aggressively, GCC extension compatibility would regress for existing users.

## Test/Build Signals
Compile-only positive signal.
