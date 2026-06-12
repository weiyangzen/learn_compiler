# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_miss_default-27.c

## Purpose
Checks cases where a control-flow prefix does not establish a universally reusable default vector mode before a loop, so the loop must still receive the right VLMax setup without redundant per-iteration reconfiguration.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vfloat32mf2_t`. Entry points under test: `f(void * restrict in, void * restrict out, int n, int cond)`. Many accesses are written as raw pointer casts from `void *`, so the test intentionally bypasses typed scalar memory APIs and forces the backend to reason from RVV object types alone.

## Control Flow
Defines 1 function(s): `f`. Uses 1 `switch` dispatch site(s) with 3 explicit case label(s) before later vector work. Contains 1 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32`.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. Its integration role is checking that loop entry still gets a correct setup when earlier control flow does not provide a reusable default mode. The file has 2 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts. Small CFG edits can change which basic block owns the surviving `vsetvli`, so line-for-line assembler expectations may need maintenance after optimizer work.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32`. Assembler checks: expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]` 4 time(s); expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au] .L[0-9]\:` 1 time(s).
