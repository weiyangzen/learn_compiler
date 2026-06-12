# Research: sources/gcc/gcc/testsuite/gcc.dg/parm-impl-decl-2.c

## Purpose
Ensures invalid label references inside parameter declarators are rejected without manufacturing stray label declarations.

## Important APIs/Data Structures
- Key callable symbols: `k`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `/* { dg-options "" } */`.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 errors.
