# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-21.c

## Purpose
Immediate-equality variant of the scalar compare stress tests. It uses `vmseq_vx` with the fixed immediate value `-16` so GCC must lower the comparison through an immediate-capable path while still honoring the same mask-result constraints under pressure.

## Important APIs and Data Structures
Important APIs are the same `vmseq_vx` families used in `narrow_constraint-19.c`, but the compare scalar is now a fixed immediate encoded directly in the intrinsic calls. The file still relies on `u16m8`, `i32m8`, and `i32m1` vectors, mask loads and stores, and large inline-asm clobber sets.

## Control Flow
Control flow again splits between hand-built register-pressure functions and loop-based comparison and update functions. The difference is that the compare operand is a compile-time constant, which exercises immediate folding and compare lowering instead of passing the scalar through a parameter register.

## Dependencies
Dependencies are `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and backend support for immediate-capable `vmseq_vx` lowering.

## Integration Points
The file integrates with GCC's immediate compare expansion and the mask allocator path shared with the variable-scalar version.

## Risks
Immediate handling can cause different instruction selection or temporary materialization than the variable-scalar case, so this file ensures those differences do not introduce `vmv` or `csrr` artifacts.

## Test/Build Signals
The build signal is compile-only with final `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}` checks.
