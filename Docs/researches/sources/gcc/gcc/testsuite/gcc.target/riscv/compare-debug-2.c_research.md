# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/compare-debug-2.c

## Purpose
Exercises compare-debug stability, making sure RISC-V optimization decisions remain consistent when GCC recompiles with debug-comparison enabled.

## Important APIs/Data Structures
- Headers consumed: `compare-debug-1.c`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file contains no executable control-flow body; it is driven entirely by preprocessor checks, directives, or declarative test metadata.

## Dependencies
- Header dependencies: `compare-debug-1.c`.
- Compiler options under test: `{ dg-options "-O -fno-tree-ch --param=max-completely-peel-times=0 -march=rv64imv -mabi=lp64d -fno-dce -fschedule-insns -fcompare-debug" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Its main compiler-facing integration is through target headers such as `compare-debug-1.c`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O -fno-tree-ch --param=max-completely-peel-times=0 -march=rv64imv -mabi=lp64d -fno-dce -fschedule-insns -fcompare-debug" }`.
