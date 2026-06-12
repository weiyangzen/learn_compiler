# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/combine-1.c

## Purpose
Validates that GCC can materialize a fixed vector literal with two scalar regions and preserve the expected element layout at runtime.

## Important APIs/Data Structures
The key data structure is `v16qi`, a 16-byte vector typedef. The only worker is `foo`, marked `noinline` and `noclone`, which writes the constructed vector through a pointer cast.

## Control Flow
`foo` builds a literal whose first eight lanes take `y` and whose last eight lanes take `x`. `main` seeds scalar values, calls `foo`, and checks both halves lane-by-lane with assertions.

## Dependencies
Headers/includes: `stdint-gcc.h`, `assert.h`. Key test options: `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This test stands alone, depending only on the RVV run harness and the GNU vector extension used by the typedef.

## Risks
The file checks data layout, not any specific mnemonic sequence, so a failure usually indicates frontend/vector constant construction drift. It does not cover larger vector sizes or floating-point constants.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-mrvv-vector-bits=zvl -O3`. Scan/build signals: No explicit dg-final scan appears in the file.
