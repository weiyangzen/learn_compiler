# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvknha-intrinsic.c

## Purpose
Compile-only RVV intrinsic coverage for `zvknha-intrinsic.c`. The file wraps target builtins from `riscv_vector.h` in tiny forwarding functions (test_vsha2cl_vv_u32mf2, test_vsha2cl_vv_u32m1_tu, test_vsha2ch_vv_u32m2, test_vsha2ch_vv_u32m4_tu, ...) so the testsuite can confirm the selected extension emits the intended RVV instructions and policy bits.

## Important APIs/Data Structures
`riscv_vector.h` builtin entry points dominate the API surface. The wrappers expose signatures such as vuint32mf2_t test_vsha2cl_vv_u32mf2(vuint32mf2_t vd, vuint32mf2_t vs2, vuint32mf2_t vs1, size_t vl); vuint32m1_t test_vsha2cl_vv_u32m1_tu(vuint32m1_t vd, vuint32m1_t vs2, vuint32m1_t vs1, size_t vl); vuint32m2_t test_vsha2ch_vv_u32m2(vuint32m2_t vd, vuint32m2_t vs2, vuint32m2_t vs1, size_t vl); vuint32m4_t test_vsha2ch_vv_u32m4_tu(vuint32m4_t vd, vuint32m4_t vs2, vuint32m4_t vs1, size_t vl); vuint32m4_t test_vsha2ms_vv_u32m4(vuint32m4_t vd, vuint32m4_t vs2, vuint32m4_t vs1, size_t vl); vuint32m8_t test_vsha2ms_vv_u32m8_tu(vuint32m8_t vd, vuint32m8_t vs2, vuint32m8_t vs1, size_t vl). Vector types (`vuint*`, `vfloat*`, `vbool*`) and scalar `size_t vl` parameters are the important data structures because they drive element width, LMUL, masking, tail policy, and scalar-vs-vector operand selection.

## Control Flow
Each test wrapper has one-step control flow: accept typed operands, immediately call the matching `__riscv_*` builtin, and return the result. The meaningful control path lives in the compiler pipeline rather than the C body, because the `dg-final` regex checks validate instruction selection, `vsetvli` policy modes, masking, immediate encoding, or dump content after compilation.

## Dependencies
Compiler options: `"-march=rv64gc_zvknha_zve64x -mabi=lp64d -O2"`. Direct source dependencies: `#include "riscv_vector.h"`. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the GCC RISC-V testsuite as a leaf compile test. It relies on the backend to map each wrapper call onto the extension-specific RVV instruction family, and it integrates with DejaGNU through `dg-do`, `dg-options`, and `dg-final` assembler scans.

## Risks
The file is tightly coupled to exact backend code generation. Risks include assembler regex brittleness, policy-bit changes (`ta/tu`, `ma/mu`), target option drift, and intrinsic signature updates in `riscv_vector.h` that would silently invalidate the intended opcode coverage.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-march=rv64gc_zvknha_zve64x -mabi=lp64d -O2"`. Validation signal count: 5 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
