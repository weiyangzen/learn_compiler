# Research: sources/gcc/gcc/testsuite/gcc.dg/flex-array-counted-by.c

## Purpose
This testcase targets `flex-array-counted-by.c` under the `gcc.dg` harness. It belongs to `counted_by` attribute coverage and focuses on front-end validation or middle-end object-size reasoning for flexible array members. Testing the correct usage of attribute counted_by. The primary harness action is compile. It is further shaped by options such as -O2.

## Important APIs/data structures
- Structs declared locally: trailing, trailing_1, trailing_array_2, trailing_array_3, trailing_array_4, trailing_array_5, trailing_array_6, trailing_array_7, and 2 more.

## Control flow
There is no meaningful callable control path; the testcase is mostly declarative. Most of the contract is encoded in declarations, initializers, or inline diagnostic directives rather than branching. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
Direct includes: <wchar.h>. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2. `dg-require-effective-target` contributes wchar. `dg-error` contributes attribute is not allowed for a non-field declaration, attribute is not allowed for a non-array or non-pointer field, attribute is not allowed for a non-flexible array member field, argument is not an identifier, attribute is not a field declaration in the same structure as, attribute is not a field declaration with an integer type, conflicts with previous declaration. This source integrates with the `counted_by` attribute rollout, mixing front-end acceptance rules with middle-end object-size propagation checks.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. The testcase assumes current attribute validation and propagation rules; layout or type-checking changes may require synchronized updates across many similar tests.

## Test/build signals
Build/test signal summary: 63 source lines, 1877 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 1 `dg-require-effective-target` markers, 8 `dg-error` markers, attribute-count propagation coverage.
