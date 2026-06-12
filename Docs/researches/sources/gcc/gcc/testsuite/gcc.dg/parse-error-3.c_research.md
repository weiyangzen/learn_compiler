# Research: sources/gcc/gcc/testsuite/gcc.dg/parse-error-3.c

## Purpose
Covers invalid initializers in old-style function parameter declarations, including labels-as-values and undeclared names.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
This is a `compile`-time parser or declaration-semantics regression. The body exists only to present the front end with malformed syntax, nonstandard prototypes, or declaration edge cases, and the inline directives define the expected recovery behavior.

## Dependencies
- The file depends mostly on the DejaGNU harness and whatever front-end defaults apply to the selected language mode.

## Integration Points
- Integration point: parser recovery, old-style declaration handling, or prototype/type-mismatch diagnostics in the C front end.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 3 errors.
