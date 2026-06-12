# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/bitmask-9.c

## Purpose
Checks that a simple masked assignment loop behaves correctly under RVV autovectorization at fixed VLMax settings. Each file varies lane count, element types, or LMUL pressure while preserving the same core control structure.

## Important APIs/Data Structures
The main data structures are `mask[N]` of type `int64_t` and `out[N]` of type `int64_t`. The test body itself is just `main` plus `assert`-based validation.

## Control Flow
`main` initializes an alternating 0/1 mask over `N=128` elements, leaves the output array zeroed, executes a single loop that stores the loop index only when the mask lane is true, and then runs a second loop that verifies either the preserved zero or the copied index.

## Dependencies
Headers/includes: `stdint-gcc.h`, `assert.h`. Key test options: `-mrvv-vector-bits=zvl -mrvv-max-lmul=m8 -O3`.

## Integration Points
These files are standalone run tests with no helper includes beyond `stdint-gcc.h`, `assert.h`. The RISC-V integration point is the fixed `-mrvv-vector-bits=zvl` mode, sometimes combined with explicit `-mrvv-max-lmul=...` settings to stress wider VLMax groupings.

## Risks
The loop is intentionally simple, so it is good at catching mask formation regressions but weak at diagnosing them. Because the source values are just indices, the test does not exercise overflow, widening, or signed-mask corner cases beyond the chosen element types.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-mrvv-vector-bits=zvl -mrvv-max-lmul=m8 -O3`. Scan/build signals: No explicit dg-final scan appears in the file.
