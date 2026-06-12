# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/clz-run.c

## Purpose
This runtime harness checks the shared CLZ template across the integer type matrix. It validates semantic agreement with `__builtin_clz` rather than only opcode selection.

## Important APIs/Data Structures
It includes `clz-template.h`, allocates `dst` and `a` arrays of length `SZ = 128` for each type, and uses the macro `RUN_ALL()` to cover eight integer types.

## Control Flow
For each type, the harness initializes `a[i] = i`, runs `vclz_<TYPE>`, and then asserts that each destination lane equals `__builtin_clz(a[i])`. The pattern is simple and intentionally broad across type widths.

## Dependencies
Its local dependency is `clz-template.h`, `assert.h`, `stdio.h`. It also depends on `assert.h` and the `riscv_v` run target.

## Integration Points
This is the runtime partner of `clz-1.c` and shares its template-generated function family. Together the pair checks both semantics and direct use of the vector CLZ instruction.

## Risks
This harness feeds zero when `i == 0`, and `__builtin_clz(0)` is undefined in C. That makes the test sensitive to target/compiler behavior for zero even though the source intent is clear.

## Test/Build Signals
Runtime success is a clean exit after all assertions; build/run signals are `dg-do run { target { riscv_v`, `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`.
