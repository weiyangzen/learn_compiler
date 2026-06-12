# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xtheadvector/prefix.c

## Purpose
This test ensures that standard RVV intrinsics are emitted with the T-Head mnemonic prefix when the `xtheadvector` extension is active. It uses a single vector add wrapper as a clean probe for instruction spelling.

## Important APIs/Data Structures
The important API is `__riscv_vadd_vv_i32m1` from `riscv_vector.h`. The file uses `vint32m1_t` operands and returns the resulting vector unchanged from the intrinsic call.

## Control Flow
Control flow is trivial: `prefix` forwards two vectors and `vl` to one intrinsic call and returns the result. All effective validation is in the final assembler regex.

## Dependencies
The source depends on `riscv_vector.h`, RV32 `xtheadvector` target options, and the backend’s mnemonic-prefix selection logic.

## Integration Points
It integrates generic RVV frontend intrinsics with T-Head backend printing rules. The test is specifically about textual opcode prefix selection, not arithmetic semantics.

## Risks
A backend could print the expected prefix while still mishandling unrelated semantics, so the coverage is narrow. The test is also intentionally tied to exact mnemonic naming.

## Test/Build Signals
The compile-only signal is the final regex `scan-assembler {\mth\.vadd\.vv\M}`, which requires the emitted add instruction to use the `th.` prefix.

