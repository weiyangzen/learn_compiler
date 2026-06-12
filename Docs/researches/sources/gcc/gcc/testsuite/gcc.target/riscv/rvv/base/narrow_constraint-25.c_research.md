# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-25.c

## Purpose
RV64 immediate-equality variant using the constant `-16`. It validates that `vmseq_vx` immediate-style compares on `u64m8`, `i64m8`, and `i64m1` vectors still satisfy mask-result constraints without repair moves under heavy pressure.

## Important APIs and Data Structures
Key APIs are the same `vmseq_vx` families used in the RV64 variable-scalar equality test, but each compare now embeds the constant `-16` directly. The important data structures remain the 64-bit vectors, the `b8` and `b64` mask results, and the large inline-asm clobber lists that leave only narrow allocation windows.

## Control Flow
The file repeats the established pattern of explicit clobber-pressure wrappers followed by looped compare and update and store wrappers. The only semantic change is the immediate operand, which forces GCC through its constant-compare lowering path while preserving the same register-allocation challenge.

## Dependencies
Dependencies are `-march=rv64gcv -mabi=lp64d -O3 -fno-sched-pressure`, `riscv_vector.h`, and correct immediate compare lowering for RV64 RVV code generation.

## Integration Points
It integrates with GCC's immediate-capable RV64 equality compare path and the shared mask allocator for wide boolean outputs.

## Risks
If immediate compares are handled through a less precise constraint model than variable-scalar compares, the backend may introduce `vmv` or `csrr` artifacts here first. The file explicitly rejects both.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`.
