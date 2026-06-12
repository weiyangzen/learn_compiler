# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/ctz-run.c

## Purpose
This runtime harness checks the shared CTZ template across several integer types while deliberately avoiding zero inputs. It validates semantic agreement with `__builtin_ctz`.

## Important APIs/Data Structures
It includes `ctz-template.h`, uses `SZ = 126`, and allocates `dst` and `a` arrays per type. The `RUN_ALL()` macro covers 8-, 16-, and 32-bit signed/unsigned types, while the 64-bit cases are visibly commented out.

## Control Flow
For each enabled type, the harness initializes `a[i] = i + 1` to avoid the undefined zero case, runs `vctz_<TYPE>`, and then asserts equality with `__builtin_ctz(a[i])` for every lane.

## Dependencies
Its local dependency is `ctz-template.h`, `assert.h`, `stdio.h`. The file also relies on `assert.h`, `stdio.h`, and the `riscv_v` run target.

## Integration Points
This runtime file pairs with `ctz-1.c` for the same template-defined function family. It also documents, by omission, that 64-bit runtime coverage is intentionally not enabled in this source.

## Risks
The commented-out 64-bit cases are a real coverage gap for this specific runtime harness. Narrow integer promotion also remains part of the contract because the builtin is applied after C integer promotions.

## Test/Build Signals
The key signals are `dg-do run { target { riscv_v`, `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`.
