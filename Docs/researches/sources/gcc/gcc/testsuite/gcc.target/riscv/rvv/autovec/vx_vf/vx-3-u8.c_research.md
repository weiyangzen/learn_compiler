# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx-3-u8.c

## Purpose
This file is a compile-only integer vector-scalar RVV regression in the `vx_vf` testsuite. It fixes one scalar type with `T=uint8_t` and one cost-model family (`vx-3`) so GCC can be checked for choosing or rejecting specific `*.vx` instruction forms.

## Important APIs/data structures
The key APIs are the included template headers `vx_binary.h`, `vx_ternary.h` and the expanded macro calls `TEST_BINARY_VX_UNSIGNED_0`, `TEST_TERNARY_VX_UNSIGNED_0`. These macro bundles generate the concrete loop bodies that the backend later lowers to instructions such as `not vadd.vx`, `not vsub.vx`, `not vrsub.vx`, `not vand.vx`, `not vor.vx`, `not vxor.vx`, `not vdivu.vx`, `not vremu.vx`, and 14 more.

## Control flow
There is no runtime entry point. The file sets DejaGNU options, includes the shared template header(s), defines the scalar type alias, and expands either bundled case-0 macros or explicit unrolled case-1/case-3 generators. After compilation, the `dg-final` scans inspect the emitted assembly and treat opcode presence or absence as the pass/fail criterion.

## Dependencies
Local includes: `vx_binary.h`, `vx_ternary.h`. DejaGNU directives constrain execution and code generation: `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv -mabi=lp64d --param=gpr2vr-cost=15" } */`, `/* { dg-final { scan-assembler-not {vadd.vx} } } */`, `/* { dg-final { scan-assembler-not {vsub.vx} } } */`, `/* { dg-final { scan-assembler-not {vrsub.vx} } } */`, `/* { dg-final { scan-assembler-not {vand.vx} } } */`, and 18 more.

## Integration points
This driver plugs into GCC's RISC-V backend and vectorizer regression flow. Together with its sibling files for other widths and signedness, it encodes how the `gpr2vr-cost` and `vr2gpr-cost` heuristics should influence integer `vx` lowering in this folder.

## Risks
These checks are intentionally brittle against code-shape changes: a backend improvement, a heuristic retune, or a macro-body refactor in `vx_binary.h` can change which opcodes appear even when semantics stay correct. Width-specific support also matters, so 64-bit variants often expect fewer `vx` forms than smaller element sizes.

## Test/build signals
Build mode is compile-only, controlled by `/* { dg-do compile } */`, `/* { dg-options "-march=rv64gcv -mabi=lp64d --param=gpr2vr-cost=15" } */`, `/* { dg-final { scan-assembler-not {vadd.vx} } } */`, `/* { dg-final { scan-assembler-not {vsub.vx} } } */`, `/* { dg-final { scan-assembler-not {vrsub.vx} } } */`, `/* { dg-final { scan-assembler-not {vand.vx} } } */`, and 18 more. The explicit assembler expectations are `not vadd.vx`, `not vsub.vx`, `not vrsub.vx`, `not vand.vx`, `not vor.vx`, `not vxor.vx`, `not vdivu.vx`, `not vremu.vx`, `not vmaxu.vx`, `not vminu.vx`, `not vsaddu.vx`, `not vssubu.vx`, `not vaaddu.vx`, `not vmacc.vx`, `not vnmsac.vx`, `not vmadd.vx`, `not vnmsub.vx`, `not vmseq.vx`, `not vmsne.vx`, `not vmsltu.vx`, and 2 more.
