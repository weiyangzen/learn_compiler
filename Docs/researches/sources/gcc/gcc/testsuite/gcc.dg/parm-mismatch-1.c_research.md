# Research: sources/gcc/gcc/testsuite/gcc.dg/parm-mismatch-1.c

## Purpose
Checks mismatch notes and conflicts between empty old-style parameter lists and modern prototypes that cannot match default argument promotions.

## Important APIs/Data Structures
- Key callable symbols: `f0`, `f1`, `f2`, `f3`.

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
- Inline expectations: 4 errors, 8 note/message checks.
