# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx-5-i8.c

## Purpose
This file is a compile-only integer vector-scalar RVV regression in the `vx_vf` testsuite. It fixes one scalar type with `T=int8_t` and one cost-model family (`vx-5`) so GCC can be checked for choosing or rejecting specific `*.vx` instruction forms.

## Important APIs/data structures
The key APIs are the included template headers `vx_binary.h` and the expanded macro calls `DEF_VX_BINARY_CASE_1_WRAP`, `DEF_VX_BINARY_REVERSE_CASE_1_WRAP`, `DEF_VX_BINARY_CASE_3_WRAP`, `MAX_FUNC_0_WARP`, `MAX_FUNC_1_WARP`, `MIN_FUNC_0_WARP`, `MIN_FUNC_1_WARP`, `SAT_S_ADD_FUNC_WRAP`, `SAT_S_SUB_FUNC_WRAP`, `AVG_FLOOR_FUNC_WRAP`, and 1 more. These macro bundles generate the concrete loop bodies that the backend later lowers to instructions such as `not vadd.vx`, `not vmul.vx`, `not vsadd.vx`, `not vssub.vx`, `vsub.vx`, `vrsub.vx`, `vand.vx`, `vor.vx`, and 6 more.

## Control flow
There is no runtime entry point. The file sets DejaGNU options, includes the shared template header(s), defines the scalar type alias, and expands either bundled case-0 macros or explicit unrolled case-1/case-3 generators. After compilation, the `dg-final` scans inspect the emitted assembly and treat opcode presence or absence as the pass/fail criterion.

## Dependencies
Local includes: `vx_binary.h`. DejaGNU directives constrain execution and code generation: `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv_zvl128b -mabi=lp64d --param=gpr2vr-cost=1 --param=vr2gpr-cost=1" } */`, `/* { dg-final { scan-assembler-not {vadd.vx} } } */`, `/* { dg-final { scan-assembler {vsub.vx} } } */`, `/* { dg-final { scan-assembler {vrsub.vx} } } */`, `/* { dg-final { scan-assembler {vand.vx} } } */`, and 10 more.

## Integration points
This driver plugs into GCC's RISC-V backend and vectorizer regression flow. Together with its sibling files for other widths and signedness, it encodes how the `gpr2vr-cost` and `vr2gpr-cost` heuristics should influence integer `vx` lowering in this folder.

## Risks
These checks are intentionally brittle against code-shape changes: a backend improvement, a heuristic retune, or a macro-body refactor in `vx_binary.h` can change which opcodes appear even when semantics stay correct. Width-specific support also matters, so 64-bit variants often expect fewer `vx` forms than smaller element sizes.

## Test/build signals
Build mode is compile-only, controlled by `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv_zvl128b -mabi=lp64d --param=gpr2vr-cost=1 --param=vr2gpr-cost=1" } */`, `/* { dg-final { scan-assembler-not {vadd.vx} } } */`, `/* { dg-final { scan-assembler {vsub.vx} } } */`, `/* { dg-final { scan-assembler {vrsub.vx} } } */`, `/* { dg-final { scan-assembler {vand.vx} } } */`, and 10 more. The explicit assembler expectations are `not vadd.vx`, `not vmul.vx`, `not vsadd.vx`, `not vssub.vx`, `vsub.vx`, `vrsub.vx`, `vand.vx`, `vor.vx`, `vxor.vx`, `vdiv.vx`, `vrem.vx`, `vmax.vx`, `vmin.vx`, `vaadd.vx`.
