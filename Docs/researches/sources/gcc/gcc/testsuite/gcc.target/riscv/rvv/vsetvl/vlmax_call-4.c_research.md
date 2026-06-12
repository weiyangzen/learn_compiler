# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_call-4.c

## Purpose
Checks how VLMax vector configuration behaves across explicit call boundaries, especially whether helper calls force extra setup or still allow stable reuse around surrounding vector loops.

## Important APIs/Data Structures
`riscv_vector.h` supplies the RVV typedefs and the compiler-visible vector ABI used by the test. Uses these RVV data types: `vfloat32mf2_t`. Entry points under test: `fn3(void)`; `f6(int8_t * restrict in, int8_t * restrict out, int n)`. Vector loads/stores are expressed through direct pointer casts from scalar pointers, which is typical for these backend tests and keeps source-level noise low.

## Control Flow
Defines 2 function(s): `fn3`, `f6`. Control flow is mostly straight-line around the vector memory operations. Contains 5 `for` loop(s), primarily small copy/update kernels used to trigger RVV mode selection. An explicit helper call `fn3` sits between vector loops, making call-clobber boundaries part of the scenario.

## Dependencies
Depends on GCC testsuite/DejaGnu handling of `dg-do compile`, `dg-options`, and `dg-final scan-assembler-times`. Compilation flags: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -O3 -fno-tree-vectorize`. `-fno-tree-vectorize` keeps the scenario focused on explicit RVV typed operations instead of front-end auto-vectorization. `-O3` in the call tests allows inter-block motion around calls while still relying on explicit RVV operations.

## Integration Points
Integrated into the GCC RISC-V RVV testsuite under `gcc.target/riscv/rvv/vsetvl`; it validates the backend `vsetvl` optimization rather than a user-facing library API. The helper-call structure makes this file relevant to interactions between register state tracking and call boundaries. The file has 2 explicit `dg-final` assembler check(s).

## Risks
The test is intentionally brittle with respect to backend instruction selection: even behavior-preserving changes can invalidate exact `scan-assembler-times` counts.

## Test/Build Signals
`dg-do compile` means the primary gate is successful compilation for the configured RV32GCV target. Build options: `-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -O3 -fno-tree-vectorize`. Assembler checks: expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]` 5 time(s); expects `vsetvli reg,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au] .L[0-9]\: vle32.v vector-reg,0\s*(reg)` 5 time(s).
