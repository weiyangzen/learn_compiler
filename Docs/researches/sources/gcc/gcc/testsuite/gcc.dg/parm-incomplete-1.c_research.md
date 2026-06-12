# Research: sources/gcc/gcc/testsuite/gcc.dg/parm-incomplete-1.c

## Purpose
Covers warnings and errors for incomplete parameter types, late-completed structs, incomplete unions, and invalid `void` parameters.

## Important APIs/Data Structures
- Types/classes: `s`, `t`, `t2`, `u`, `specifier`.
- Key callable symbols: `f`, `void`, `h`, `v`, `q`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-std=gnu17`.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings, 3 errors.
