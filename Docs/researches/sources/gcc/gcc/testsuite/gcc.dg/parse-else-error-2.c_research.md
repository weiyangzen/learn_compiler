# Research: sources/gcc/gcc/testsuite/gcc.dg/parse-else-error-2.c

## Purpose
Variant of the malformed `if`/`else` regression that also checks recovery at end of file after the original brace mismatch.

## Important APIs/Data Structures
- Key callable symbols: `f`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-fsyntax-only`.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 2 errors.
