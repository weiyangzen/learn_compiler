# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_bb_prop-19.c

## Purpose
Exercises propagation of VLMax vector configuration across basic-block boundaries, including branches, joins, and multi-function patterns that should share or deliberately separate `vsetvli` state.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vfloat32mf2_t`. Entry points under test: `f6(int * restrict in, int * restrict out, int n, int cond)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low.

## Control Flow
Defines 1 function(s): `f6`. Uses 2 `if` condition(s) and 2 `else` arm(s) to create alternate basic blocks before or inside vector regions. Contains 1 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -mtune=rocket`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization. `-mtune=rocket` makes the test sensitive to tune-specific code-generation choices in addition to generic RVV legality.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. The multi-function layout gives the testsuite several basic-block shapes in one compilation unit, increasing coverage per assembler scan. The file has 2 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -mtune=rocket`. Assembler checks: expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]` 2 time(s); expects `add a[0-7],a[0-7],a[0-7] .L[0-9]\: vle32.v vector-reg,0\s*(reg)` 1 time(s).
