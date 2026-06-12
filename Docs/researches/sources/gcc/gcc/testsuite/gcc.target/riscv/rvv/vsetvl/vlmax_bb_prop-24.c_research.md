# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_bb_prop-24.c

## Purpose
Exercises propagation of VLMax vector configuration across basic-block boundaries, including branches, joins, and multi-function patterns that should share or deliberately separate `vsetvli` state.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vbool16_t`, `vbool1_t`, `vbool2_t`, `vbool32_t`, `vbool4_t`, `vbool64_t`, `vbool8_t`. Entry points under test: `f(int * restrict in, int * restrict out, int n, int cond)`; `f2(int * restrict in, int * restrict out, int n, int cond)`; `f3(int * restrict in, int * restrict out, int n, int cond)`; `f4(int * restrict in, int * restrict out, int n, int cond)`; `f5(int * restrict in, int * restrict out, int n, int cond)`; `f6(int * restrict in, int * restrict out, int n, int cond)`; `f7(int * restrict in, int * restrict out, int n, int cond)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low.

## Control Flow
Defines 7 function(s): `f`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`. Uses 14 `if` condition(s) and 7 `else` arm(s) to create alternate basic blocks before or inside vector regions. Contains 7 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. The multi-function layout gives the testsuite several basic-block shapes in one compilation unit, increasing coverage per assembler scan. The file has 14 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work. Mask types (`vbool*`) encode LMUL indirectly, so misunderstandings there can cause subtle false positives or false negatives in expected mode counts.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. Assembler checks: expects `vsetvli reg,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf4,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf2,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m1,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m2,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m4,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m8,\s*t[au],\s*m[au]` 3 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au] .L[0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf4,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*mf2,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m1,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m2,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m4,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s); expects `vsetvli reg,\s*zero,\s*e8,\s*m8,\s*t[au],\s*m[au] .L[0-9][0-9]\:` 1 time(s).
