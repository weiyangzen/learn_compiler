# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat_run-4.c

## Purpose
This runtime test validates the floating-point alternating pattern from `repeat-4.c`. It confirms that `sf` vectors alternate exactly between `a` and `b`.

## Important APIs/Data Structures
The file includes `repeat-4.c`, gaining `vnx4sf`, `vnx8sf`, `vnx16sf`, `vnx32sf`, and the corresponding helpers. Results are stored into plain `float` arrays for comparison.

## Control Flow
`main` sets two float values, calls each helper, and checks every output lane using parity. Even positions must equal `a` and odd positions must equal `b`.

## Dependencies
It depends on `repeat-4.c`, GCC vector-to-array memory compatibility, and the RVV runtime environment. The test relies on exact float equality because the helpers only move literals.

## Integration Points
This file is the semantic counterpart to the compile-only float repetition test. It shows that the chosen vector-move lowering preserves precise lane placement for floating-point values.

## Risks
Exact float equality is safe here but would be fragile if arithmetic were added later. Only single-precision vectors are covered.

## Test/Build Signals
The test passes when all four output arrays alternate exactly between `-9523.33` and `8156.55`. Any deviation aborts.
