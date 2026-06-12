# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-2.c

## Purpose
This compile test covers `memcpy` lowering through GCC's cpymem pattern on RVV targets. The file is meant to prove that looped vector loads/stores or single-register moves are emitted instead of a late libcall when the copy shape is suitable.

## Important APIs/data structures
Key vector/data types: `c`, `s`. Defined functions: `f1`, `f2`, `f3`.

## Control flow
The file defines 3 top-level function(s): `f1`, `f2`, `f3`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Build options pin the target configuration to `-O1 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`. The DejaGnu action is `compile target ! riscv_abi_e`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. These files also touch GCC middle-end builtin expansion for string operations, so changes in generic builtin lowering can break them even when RVV instruction patterns stay unchanged.

## Risks
These tests are sensitive to heuristics such as length thresholds, LMUL selection, alignment assumptions, and libcall-vs-inline policy, so backend or middle-end tuning can change the expected sequence.

## Test/build signals
Mode: `compile target ! riscv_abi_e`. Command-line options: `-O1 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8`. Final checks: `check-function-bodies "**" ""`. Assembler/tree expectations mention `**`.
