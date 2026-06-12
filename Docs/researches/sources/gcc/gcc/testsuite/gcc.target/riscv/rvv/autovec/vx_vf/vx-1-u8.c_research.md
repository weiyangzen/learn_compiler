# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx-1-u8.c

## Purpose
This file is a compile-only integer vector-scalar RVV regression in the `vx_vf` testsuite. It fixes one scalar type with `T=uint8_t` and one cost-model family (`vx-1`) so GCC can be checked for choosing or rejecting specific `*.vx` instruction forms.

## Important APIs/data structures
The key APIs are the included template headers `vx_binary.h`, `vx_ternary.h` and the expanded macro calls `TEST_BINARY_VX_UNSIGNED_0`, `TEST_TERNARY_VX_UNSIGNED_0`. These macro bundles generate the concrete loop bodies that the backend later lowers to instructions such as `vadd.vx x1`, `vsub.vx x1`, `vrsub.vx x1`, `vand.vx x1`, `vor.vx x1`, `vxor.vx x1`, `vdivu.vx x1`, `vremu.vx x1`, and 14 more.

## Control flow
There is no runtime entry point. The file sets DejaGNU options, includes the shared template header(s), defines the scalar type alias, and expands either bundled case-0 macros or explicit unrolled case-1/case-3 generators. After compilation, the `dg-final` scans inspect the emitted assembly and treat opcode presence or absence as the pass/fail criterion.

## Dependencies
Local includes: `vx_binary.h`, `vx_ternary.h`. DejaGNU directives constrain execution and code generation: `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv -mabi=lp64d --param=gpr2vr-cost=0" } */`, `/* { dg-final { scan-assembler-times {vadd.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vsub.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vrsub.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vand.vx} 1 } } */`, and 18 more.

## Integration points
This driver plugs into GCC's RISC-V backend and vectorizer regression flow. Together with its sibling files for other widths and signedness, it encodes how the `gpr2vr-cost` and `vr2gpr-cost` heuristics should influence integer `vx` lowering in this folder.

## Risks
These checks are intentionally brittle against code-shape changes: a backend improvement, a heuristic retune, or a macro-body refactor in `vx_binary.h` can change which opcodes appear even when semantics stay correct. Width-specific support also matters, so 64-bit variants often expect fewer `vx` forms than smaller element sizes.

## Test/build signals
Build mode is compile-only, controlled by `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv -mabi=lp64d --param=gpr2vr-cost=0" } */`, `/* { dg-final { scan-assembler-times {vadd.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vsub.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vrsub.vx} 1 } } */`, `/* { dg-final { scan-assembler-times {vand.vx} 1 } } */`, and 18 more. The explicit assembler expectations are `vadd.vx x1`, `vsub.vx x1`, `vrsub.vx x1`, `vand.vx x1`, `vor.vx x1`, `vxor.vx x1`, `vdivu.vx x1`, `vremu.vx x1`, `vmaxu.vx x2`, `vminu.vx x2`, `vsaddu.vx x1`, `vssubu.vx x1`, `vaaddu.vx x2`, `vmacc.vx x1`, `vnmsac.vx x1`, `vmadd.vx x1`, `vnmsub.vx x1`, `vmseq.vx x1`, `vmsne.vx x1`, `vmsltu.vx x1`, and 2 more.
