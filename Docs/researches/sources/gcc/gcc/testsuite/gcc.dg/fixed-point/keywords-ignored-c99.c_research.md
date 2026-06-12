# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/keywords-ignored-c99.c

## Purpose
This testcase targets `keywords-ignored-c99.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. Fixed-point keywords are not reserved for c99. The primary harness action is compile. It is further shaped by options such as -std=c99. The visible entry surface is centered on _Fract, _Accum, _Sat, foo1, foo2, foo3.

## Important APIs/data structures
- Functions or macro-generated entry points: _Fract, _Accum, _Sat, foo1, foo2, foo3.

## Control flow
Execution or semantic triggering flows through _Fract, _Accum, _Sat, foo1, foo2, foo3. Visible statement flow includes 6 `return`.

## Dependencies
The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=c99. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 37 source lines, 393 bytes, 1 `dg-do` markers, 1 `dg-options` markers, fixed-point language coverage.
