# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_complex_loop-2.c

## Purpose
Stresses VLMax propagation through nested loops with mixed vector element widths and branch-heavy loop bodies.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vbool1_t`, `vfloat32mf2_t`, `vint8mf8_t`, `vuint16mf2_t`, `vuint16mf4_t`. Entry points under test: `f(int32_t * restrict in, int32_t * restrict out, size_t n, size_t m, int cond)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low.

## Control Flow
Defines 1 function(s): `f`. Uses 5 `if` condition(s) and 5 `else` arm(s) to create alternate basic blocks before or inside vector regions. Contains nested looping with 2 total `for` loop(s), so the test stresses propagation through inner-loop headers and exits.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. Its integration role is stressing loop-aware propagation in branch-dense kernels. The file has 5 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work. Mask types (`vbool*`) encode LMUL indirectly, so misunderstandings there can cause subtle false positives or false negatives in expected mode counts.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize`. Assembler checks: expects `vsetvli` 5 time(s); uses an explicit assembler count assertion; uses an explicit assembler count assertion; uses an explicit assembler count assertion; uses an explicit assembler count assertion.
