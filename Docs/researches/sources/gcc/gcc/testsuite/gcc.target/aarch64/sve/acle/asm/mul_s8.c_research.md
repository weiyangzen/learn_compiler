# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_s8.c

## Purpose
This file exercises signed 8-bit SVE integer multiply. Like the wider signed multiply tests, it also checks immediate-specific optimizations such as converting multiply-by-power-of-two into shifts.

## Important APIs/Data Structures
Key entry points are `svmul_s8_m`, `svmul_s8_z`, `svmul_s8_x`, `svmul_n_s8_m`, `svmul_n_s8_z`, `svmul_n_s8_x`, and overloaded `svmul_m`, `svmul_z`, `svmul_x`. The file uses `svdup_s8`, `svptrue_b8`, and defines `MAXPOW` as `1<<6`. Important types are `svint8_t` and scalar `int8_t`.

## Control Flow
The test matrix spans vector-vector, scalar-register, duplicated-constant, and immediate cases under `_m`, `_z`, and `_x` modes. Immediate `4`, `MAXPOW`, and `INT8_MIN` are expected to lower to `lsl`; multiplying by `1` becomes a no-op or `sel`, and multiplying by `-1` becomes `neg`. Tied and untied cases make sure the backend uses `movprfx` only when register reuse requires it.

## Dependencies
The file depends on `test_sve_acle.h` for harness macros and ACLE declarations. Assembly checking is delegated to the standard DejaGnu `check-function-bodies` footer.

## Integration Points
This is a join point between ACLE intrinsic spelling and small-width integer optimization in GCC’s SVE backend. It checks that narrow integer semantics still feed the same combine rules as wider types while preserving predication behavior.

## Risks
Narrow integer tests are vulnerable to backend changes that accidentally widen operations or alter the chosen canonical form. The shift-based optimizations are also sensitive to immediate handling, so a small combine change can break the regex without changing observable arithmetic.

## Test/Build Signals
The key signal is a successful `check-function-bodies` pass over 63 named functions. Expected assembly includes `mul`, `lsl`, `sel`, `neg`, `mov`, `movprfx`, and `ptrue`.
