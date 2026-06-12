# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/loop-index.c

## Purpose
This testcase targets `loop-index.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. C99 6.8.5.2: The for statement. Based on the test from ../dfp/. The primary harness action is run. It is further shaped by options such as -std=gnu99. The visible entry surface is centered on FUNC, abort, main, sf, f, lf, llf, usf, and 27 more.

## Important APIs/data structures
- Functions or macro-generated entry points: FUNC, abort, main, sf, f, lf, llf, usf, and 27 more.
- Preprocessor fixtures: FUNC.

## Control flow
Execution or semantic triggering flows through FUNC, abort, main, sf, f, lf, llf, usf, and 27 more. Visible statement flow includes 1 `if`, 1 `for`, 1 `return`. Macro expansion is part of the control structure: families of functions or checks are generated once per fixed-point type variant.

## Dependencies
Runtime tests use `abort` as the failure signal expected by the DejaGnu run harness. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes run. `dg-options` contributes -std=gnu99. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
Runtime assertions depend on target execution semantics, so backend lowering or constant-folding changes can surface as failures. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 91 source lines, 1836 bytes, 1 `dg-do` markers, 1 `dg-options` markers, fixed-point language coverage.
