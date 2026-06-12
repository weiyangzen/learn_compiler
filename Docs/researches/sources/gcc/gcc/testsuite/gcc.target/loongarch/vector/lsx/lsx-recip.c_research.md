# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-recip.c

## Purpose
This file checks direct reciprocal formation from `1 / x` loops for both single-precision and double-precision data, and specifically verifies that LSX reciprocal instructions replace ordinary vector divide instructions.

## Important APIs/data structures
The file uses `float a[4], b[4]` and `double da[2], db[2]`. The important signals are `scan-assembler "vfrecip.s"`, `scan-assembler "vfrecip.d"`, and negative checks for `vfdiv.s` and `vfdiv.d`.

## Control flow
`foo1` loops across four floats and computes `a[i] = 1 / b[i]`. `foo2` loops across two doubles and computes `da[i] = 1 / db[i]`. With `-O2 -mlsx -fno-vect-cost-model`, the optimizer is expected to vectorize both loops and choose reciprocal instructions over divide instructions.

## Dependencies
This test depends on LSX vectorization, reciprocal peephole or pattern recognition for literal `1/x`, and backend support for both `vfrecip.s` and `vfrecip.d`. The `-fno-vect-cost-model` flag is important because it reduces profitability gating for such small loops.

## Integration points
It exercises canonical reciprocal detection in the optimizer and makes that detection visible at the backend instruction level for both FP widths. The negative divide checks make it stronger than presence-only tests.

## Risks
The file still validates only mnemonic choice, not numerical quality. It also assumes the optimizer will choose vectorized reciprocal formation for these fixed loop sizes; heuristic changes could make the test fragile.

## Test/build signals
The pass condition is compile success, presence of both `vfrecip.s` and `vfrecip.d`, and absence of both `vfdiv.s` and `vfdiv.d`. Any divide residue indicates missed reciprocal canonicalization.
