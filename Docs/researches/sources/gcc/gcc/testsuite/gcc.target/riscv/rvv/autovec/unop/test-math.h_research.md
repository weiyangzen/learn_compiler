# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/test-math.h

## Purpose
Provides reusable test scaffolding for the unary math tests in this directory. It centralizes loop kernels, input/reference initialization, assertions, and floating-point rounding-mode helpers so individual tests can stay minimal.

## Important APIs/Data Structures
Important interfaces are `TEST_UNARY_CALL`, `TEST_UNARY_CALL_CVT`, `TEST_COND_UNARY_CALL`, `TEST_INIT`, `TEST_INIT_CVT`, `TEST_ASSERT`, `RUN_TEST`, `RUN_TEST_CVT`. It also exposes rounding-mode constants `FRM_RNE`, `FRM_RTZ`, `FRM_RDN`, `FRM_RUP`, `FRM_RMM`, `FRM_DYN` plus inline asm helpers `set_rm` and `get_fflags`.

## Control Flow
Each macro expands to a simple counted loop over arrays supplied by the including translation unit. The run macros sequence initialization, execution, and assertion in one place. The two inline helpers issue raw `fsrm` and `frflags` instructions, so callers can steer and observe the floating-point environment.

## Dependencies
This file depends mainly on the DejaGnu dg directives embedded in its leading comments.

## Integration Points
This header is an internal dependency for the unary math tests rather than a standalone test. It plugs directly into DejaGnu-driven source files that include it and then instantiate only the macros they need.

## Risks
Because the file encodes test control flow as macros, naming collisions or accidental re-expansion can be hard to debug. The inline assembly also assumes a RISC-V floating-point environment is available; including it in a mismatched target configuration would fail for infrastructural reasons.

## Test/Build Signals
Test mode is `unspecified`. Scan/build signals: No explicit dg-final scan appears in the file.
