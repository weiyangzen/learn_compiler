# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-12.c

## Purpose
Constraint regression for indexed loads whose narrow result type is smaller than the index vector driving the access. It focuses on `vluxei64` forms that produce `i8mf8` or `i8m1` results from 64-bit index vectors, combining masked and tail-preserving variants under long live ranges.

## Important APIs and Data Structures
Important APIs include `__riscv_vle64_v_u64m1`, `__riscv_vle64_v_u64m8`, `__riscv_vluxei64_v_i8mf8`, `__riscv_vluxei64_v_i8m1_tu`, `__riscv_vlm_v_b64`, and `__riscv_vlm_v_b8`, with auxiliary `vadd` and `vse64` operations keeping the wide index vectors live. The critical data structures are the large index vectors and the much narrower result vectors they feed.

## Control Flow
The file uses simple wrappers, looped wrappers, repeated tail-undisturbed reloads, and multi-index live-range cases. Those patterns test whether GCC can keep the narrow result in a legal place while the wide index group remains live, even when masked updates and follow-on stores are present.

## Dependencies
Dependencies are `-march=rv64gcv -mabi=lp64d -O3`, RVV indexed-load intrinsic support in `riscv_vector.h`, and backend modeling of indexed-load register constraints.

## Integration Points
It integrates with the RISC-V backend path for `vluxei64` expansion and the allocator's handling of mixed-width producer and consumer relationships.

## Risks
Unlike most narrow-constraint files, this one explicitly allows exactly one `vmv`, indicating one compensating move is considered unavoidable in the current design. It still forbids any `csrr` traffic, so allocator regressions beyond that single move remain detectable.

## Test/Build Signals
The test and build signals are compile success, `scan-assembler-times {vmv} 1`, and `scan-assembler-not {csrr}`.
