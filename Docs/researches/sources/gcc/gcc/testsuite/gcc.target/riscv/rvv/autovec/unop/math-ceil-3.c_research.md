# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/math-ceil-3.c

## Purpose
This compile-only file checks RVV lowering for `__builtin_ceilf` on `float` values. It is the conditional form that preserves old elements when the predicate is false.

## Important APIs/Data Structures
The executable body is created by the unlisted helper macro `TEST_COND_UNARY_CALL(float, __builtin_ceilf)`. The visible regex comment documents the expected instruction story: save/restore rounding mode, absolute value, compare against zero, convert through integer space, and restore sign; the conditional variant also expects a `vmerge.vvm`.

## Control Flow
The concrete loop body is hidden in the unlisted helper header, but this file clearly targets an element-wise ceil transform. In the conditional variant, the documented `vmerge` indicates a masked merge path rather than unconditional overwrite.

## Dependencies
It includes the unlisted helper `test-math.h`, which is outside the allowed analysis set, plus DejaGNU `check-function-bodies`. Target options differ slightly between the `_Float16` RV64GCV+ZVFH file and the float/double RV64GCV files.

## Integration Points
These four files are a small matrix across scalar type and conditionality. They sit beside other unary math tests in GCC’s RVV autovec suite and use the same macro-driven function-body checking pattern.

## Risks
The files are very sensitive to exact codegen because the rounding-mode management sequence is part of the contract. Any backend change that is semantically correct but reorganizes the conversion/sign logic can invalidate the regex comment.

## Test/Build Signals
The decisive signals are `dg-do compile`, `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math -fno-schedule-insns -fno-schedule-insns2`, `check-function-bodies pseudo-assembly match`.
