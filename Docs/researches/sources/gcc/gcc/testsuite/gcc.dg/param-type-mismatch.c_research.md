# Research: sources/gcc/gcc/testsuite/gcc.dg/param-type-mismatch.c

## Purpose
Exercises rich caret diagnostics for argument-type mismatches where warning-class diagnostics are expected because `-fpermissive` is enabled.

## Important APIs/Data Structures
- Key callable symbols: `callee_1`, `test_1`, `callee_2`, `test_2`, `callee_3`, `test_3`, `test_4`, `callee_4`, `callee_5`, `test_5`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-fpermissive -fdiagnostics-show-caret -Wpointer-sign`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/param-type-mismatch-2.c`.
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 7 warnings, 2 errors, 9 note/message checks.
