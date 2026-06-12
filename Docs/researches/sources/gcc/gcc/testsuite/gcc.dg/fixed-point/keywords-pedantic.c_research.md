# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/keywords-pedantic.c

## Purpose
This testcase targets `keywords-pedantic.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. Fixed-point is a GCC extension. The primary harness action is compile. It is further shaped by options such as -std=gnu99 -pedantic.

## Important APIs/data structures
- The testcase keeps a minimal API surface and relies mainly on declarations, literals, and DejaGnu expectations.

## Control flow
There is no meaningful callable control path; the testcase is mostly declarative. Most of the contract is encoded in declarations, initializers, or inline diagnostic directives rather than branching. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu99 -pedantic. `dg-warning` contributes GCC extension|ISO C. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 9 source lines, 335 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 4 `dg-warning` markers, fixed-point language coverage.
