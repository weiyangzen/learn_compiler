# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvbc-intrinsic.c

## Purpose
Compile-only RVV intrinsic coverage for `zvbc-intrinsic.c`. The file wraps target builtins from `riscv_vector.h` in tiny forwarding functions (test_vclmul_vv_u64m1, test_vclmul_vx_u64m1, test_vclmul_vv_u64m2_m, test_vclmul_vx_u64m2_m, ...) so the testsuite can confirm the selected extension emits the intended RVV instructions and policy bits.

## Important APIs/Data Structures
`riscv_vector.h` builtin entry points dominate the API surface. The wrappers expose signatures such as vuint64m1_t test_vclmul_vv_u64m1(vuint64m1_t vs2, vuint64m1_t vs1, size_t vl); vuint64m1_t test_vclmul_vx_u64m1(vuint64m1_t vs2, uint64_t rs1, size_t vl); vuint64m2_t test_vclmul_vv_u64m2_m(vbool32_t mask, vuint64m2_t vs2, vuint64m2_t vs1, size_t vl); vuint64m2_t test_vclmul_vx_u64m2_m(vbool32_t mask, vuint64m2_t vs2, uint64_t rs1, size_t vl); vuint64m4_t test_vclmul_vv_u64m4_tumu(vbool16_t mask, vuint64m4_t maskedoff, vuint64m4_t vs2, vuint64m4_t vs1, size_t vl); vuint64m4_t test_vclmul_vx_u64m4_tumu(vbool16_t mask, vuint64m4_t maskedoff, vuint64m4_t vs2, uint64_t rs1, size_t vl); .... Vector types (`vuint*`, `vfloat*`, `vbool*`) and scalar `size_t vl` parameters are the important data structures because they drive element width, LMUL, masking, tail policy, and scalar-vs-vector operand selection.

## Control Flow
Each test wrapper has one-step control flow: accept typed operands, immediately call the matching `__riscv_*` builtin, and return the result. The meaningful control path lives in the compiler pipeline rather than the C body, because the `dg-final` regex checks validate instruction selection, `vsetvli` policy modes, masking, immediate encoding, or dump content after compilation.

## Dependencies
Compiler options: `"-march=rv64gc_zvbc -mabi=lp64d -O2"`. Direct source dependencies: `#include "riscv_vector.h"`. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the GCC RISC-V testsuite as a leaf compile test. It relies on the backend to map each wrapper call onto the extension-specific RVV instruction family, and it integrates with DejaGNU through `dg-do`, `dg-options`, and `dg-final` assembler scans.

## Risks
The file is tightly coupled to exact backend code generation. Risks include assembler regex brittleness, policy-bit changes (`ta/tu`, `ma/mu`), target option drift, and intrinsic signature updates in `riscv_vector.h` that would silently invalidate the intended opcode coverage.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-march=rv64gc_zvbc -mabi=lp64d -O2"`. Validation signal count: 10 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
