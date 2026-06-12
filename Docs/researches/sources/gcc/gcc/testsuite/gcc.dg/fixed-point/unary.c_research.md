# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/unary.c

## Purpose
This testcase targets `unary.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. C99 6.5.3 Unary operators. Check unary operators ++ -- + - !. The primary harness action is run. It is further shaped by options such as -std=gnu99. The visible entry surface is centered on main, abort.

## Important APIs/data structures
- Functions or macro-generated entry points: main, abort.
- Preprocessor fixtures: INCDEC, FRACT_INCDEC, FRACT_SAT_INCDEC, FRACT_SAT_UNS_INCDEC, PLUS, NEG, FRACT_SAT_NEG, UNS_NEG, and 2 more.

## Control flow
Execution or semantic triggering flows through main, abort. Visible statement flow includes 27 `if`, 1 `return`.

## Dependencies
Runtime tests use `abort` as the failure signal expected by the DejaGnu run harness. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes run. `dg-options` contributes -std=gnu99. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
Runtime assertions depend on target execution semantics, so backend lowering or constant-folding changes can surface as failures. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 256 source lines, 7021 bytes, 1 `dg-do` markers, 1 `dg-options` markers, fixed-point language coverage.
