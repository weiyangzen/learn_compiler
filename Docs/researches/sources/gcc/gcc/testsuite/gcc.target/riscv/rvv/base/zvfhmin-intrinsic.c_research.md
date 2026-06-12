# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/zvfhmin-intrinsic.c

## Purpose
Compile-only RVV intrinsic coverage for `zvfhmin-intrinsic.c`. The file wraps target builtins from `riscv_vector.h` in tiny forwarding functions (test_vfncvt_f_f_w_f16mf4, test_vfncvt_f_f_w_f16mf2, test_vfncvt_f_f_w_f16m1, test_vfncvt_f_f_w_f16m2, ...) so the testsuite can confirm the selected extension emits the intended RVV instructions and policy bits.

## Important APIs/Data Structures
`riscv_vector.h` builtin entry points dominate the API surface. The wrappers expose signatures such as vfloat16mf4_t test_vfncvt_f_f_w_f16mf4(vfloat32mf2_t src, size_t vl); vfloat16mf2_t test_vfncvt_f_f_w_f16mf2(vfloat32m1_t src, size_t vl); vfloat16m1_t test_vfncvt_f_f_w_f16m1(vfloat32m2_t src, size_t vl); vfloat16m2_t test_vfncvt_f_f_w_f16m2(vfloat32m4_t src, size_t vl); vfloat16m4_t test_vfncvt_f_f_w_f16m4(vfloat32m8_t src, size_t vl); vfloat32mf2_t test_vfwcvt_f_f_v_f32mf2(vfloat16mf4_t src, size_t vl); .... Vector types (`vuint*`, `vfloat*`, `vbool*`) and scalar `size_t vl` parameters are the important data structures because they drive element width, LMUL, masking, tail policy, and scalar-vs-vector operand selection.

## Control Flow
Each test wrapper has one-step control flow: accept typed operands, immediately call the matching `__riscv_*` builtin, and return the result. The meaningful control path lives in the compiler pipeline rather than the C body, because the `dg-final` regex checks validate instruction selection, `vsetvli` policy modes, masking, immediate encoding, or dump content after compilation.

## Dependencies
Compiler options: `"-march=rv64gcv_zvfhmin -mabi=lp64 -O3"`. Direct source dependencies: `#include "riscv_vector.h"`. Validation depends on DejaGNU `dg-final` scanning directives embedded in the file.

## Integration Points
The file integrates with the GCC RISC-V testsuite as a leaf compile test. It relies on the backend to map each wrapper call onto the extension-specific RVV instruction family, and it integrates with DejaGNU through `dg-do`, `dg-options`, and `dg-final` assembler scans.

## Risks
The file is tightly coupled to exact backend code generation. Risks include assembler regex brittleness, policy-bit changes (`ta/tu`, `ma/mu`), target option drift, and intrinsic signature updates in `riscv_vector.h` that would silently invalidate the intended opcode coverage.

## Test/Build Signals
Build signal: DejaGNU `compile` with options `"-march=rv64gcv_zvfhmin -mabi=lp64 -O3"`. Validation signal count: 12 embedded postconditions. Successful execution means the file either compiles, runs, or emits the expected dump/diagnostic patterns under the configured RISC-V RVV target.
