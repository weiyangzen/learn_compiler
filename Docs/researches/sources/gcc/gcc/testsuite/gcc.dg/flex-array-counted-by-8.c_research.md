# Research: sources/gcc/gcc/testsuite/gcc.dg/flex-array-counted-by-8.c

## Purpose
This testcase targets `flex-array-counted-by-8.c` under the `gcc.dg` harness. It belongs to `counted_by` attribute coverage and focuses on front-end validation or middle-end object-size reasoning for flexible array members. Allowed redefinitions of the same struct in the same scope, with the same counted_by attribute. The primary harness action is compile. It is further shaped by options such as -std=c23. The visible entry surface is centered on test, test1, test_2, test_3.

## Important APIs/data structures
- Functions or macro-generated entry points: test, test1, test_2, test_3.
- Structs declared locally: f, h, nested_f, nested_h.
- Attributes exercised directly: counted_by (b, counted_by (c, counted_by (n.

## Control flow
Execution or semantic triggering flows through test, test1, test_2, test_3. Most of the contract is encoded in declarations, initializers, or inline diagnostic directives rather than branching. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
Attribute handling participates via counted_by (b, counted_by (c, counted_by (n. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=c23. `dg-error` contributes redefinition of struct or union, incompatible types when assigning to type. This source integrates with the `counted_by` attribute rollout, mixing front-end acceptance rules with middle-end object-size propagation checks.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. The testcase assumes current attribute validation and propagation rules; layout or type-checking changes may require synchronized updates across many similar tests.

## Test/build signals
Build/test signal summary: 127 source lines, 2196 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 5 `dg-error` markers, attribute-count propagation coverage.
