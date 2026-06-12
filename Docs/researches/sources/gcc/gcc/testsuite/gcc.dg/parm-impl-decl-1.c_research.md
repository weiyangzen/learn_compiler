# Research: sources/gcc/gcc/testsuite/gcc.dg/parm-impl-decl-1.c

## Purpose
Regression for implicit function declarations and odd parameter prototype contexts in GNU89 mode, including attributes and `sizeof` expressions.

## Important APIs/Data Structures
- Key callable symbols: `f`, `f1`, `g`, `h`, `i`, `f2`, `f3`, `g3`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-std=gnu89`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/parm-impl-decl-3.c`.
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings.
