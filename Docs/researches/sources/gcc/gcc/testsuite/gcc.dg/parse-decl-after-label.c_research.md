# Research: sources/gcc/gcc/testsuite/gcc.dg/parse-decl-after-label.c

## Purpose
Error-recovery regression for a declaration placed immediately after a label in pedantic C17 mode.

## Important APIs/Data Structures
- Key callable symbols: `f`.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- Key harness options: `-std=c17 -pedantic-errors -fsyntax-only`.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 errors.
