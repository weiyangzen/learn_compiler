# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-frecipe-builtin.c

## Purpose
This file is a focused builtin smoke test for the LSX reciprocal-estimate and reciprocal-square-root-estimate instructions that require `-mfrecipe`.

## Important APIs/data structures
It includes `lsxintrin.h` and uses vector types `v4f32` and `v2f64`. The key APIs are `__builtin_lsx_vfrecipe_s`, `__builtin_lsx_vfrecipe_d`, `__builtin_lsx_vfrsqrte_s`, and `__builtin_lsx_vfrsqrte_d`.

## Control flow
Each function is a one-line wrapper that returns the result of one builtin call. There is no branching or runtime harness. DejaGnu compiles with `-mlsx -mfrecipe` and then checks that each function body produced the exact expected mnemonic once.

## Dependencies
This file depends on the LSX intrinsic header for type declarations, GCC builtin lowering for the `-mfrecipe` extension subset, and assembler scan directives. It also depends on LSX floating-point vector register classes being enabled by `-mlsx`.

## Integration points
The test sits between user-facing intrinsic declarations and internal builtin expansion. It confirms that the extra estimate instructions are available only when their feature flag is present and that single-precision and double-precision forms map correctly.

## Risks
As with most assembly-scan tests, it can miss operand-order or semantic issues if the opcode text still matches. It also does not check runtime accuracy of the estimate instructions, only their availability and mnemonic selection.

## Test/build signals
Pass criteria are successful compilation and one assembly hit each for `vfrecipe.s`, `vfrecipe.d`, `vfrsqrte.s`, and `vfrsqrte.d`. Missing support or incorrect gating by `-mfrecipe` would break the test.
