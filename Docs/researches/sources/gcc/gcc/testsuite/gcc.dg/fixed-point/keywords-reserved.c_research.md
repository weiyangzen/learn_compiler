# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/keywords-reserved.c

## Purpose
This testcase targets `keywords-reserved.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. N1169 6.4.1: Keywords. C99 6.4.1(2): Keywords. Fixed-point keywords cannot be used in other contexts. The primary harness action is compile. It is further shaped by options such as -std=gnu99. The visible entry surface is centered on _Fract, _Accum, _Sat, foo1, foo2, foo3.

## Important APIs/data structures
- Functions or macro-generated entry points: _Fract, _Accum, _Sat, foo1, foo2, foo3.

## Control flow
Execution or semantic triggering flows through _Fract, _Accum, _Sat, foo1, foo2, foo3. Visible statement flow includes 6 `return`. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu99. `dg-error` appears 9 time(s). This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 39 source lines, 665 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 9 `dg-error` markers, fixed-point language coverage.
