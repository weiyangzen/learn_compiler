# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/intrinsic-detection-bitmanip.c

## Purpose
Runs as a preprocessor-only feature-detection test that verifies which RISC-V intrinsic macros are or are not defined after including the target header.

## Important APIs/Data Structures
- Headers consumed: `riscv_bitmanip.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file contains no executable control-flow body; it is driven entirely by preprocessor checks, directives, or declarative test metadata.

## Dependencies
- Header dependencies: `riscv_bitmanip.h`.
- Compiler options under test: `{ dg-options "-march=rv64gc -mabi=lp64d" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Its main compiler-facing integration is through target headers such as `riscv_bitmanip.h`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do preprocess }`.
- Options: `{ dg-options "-march=rv64gc -mabi=lp64d" }`.
