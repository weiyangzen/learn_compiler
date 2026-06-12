# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/consecutive-1.c

## Purpose
Compile-only test for a special `__builtin_shufflevector` case where the requested lanes form a consecutive slice repeated in the result. GCC is expected to recognize that this is a gather pattern, not a general permutation.

## Important APIs/Data Structures
The file defines vector typedefs `vnx4i`, `vnx4ui`. and mask macros `MASK_4`. The worker set is None called out directly in this file.

## Control Flow
Each worker returns a vector assembled from one repeated consecutive region of the second input vector. DejaGnu compiles the shuffles and checks that GCC emits `vrgather.vi` rather than a more complicated sequence.

## Dependencies
Headers/includes: `stdint-gcc.h`. Key test options: `-march=rv64gcv -mabi=lp64d -O3 -mrvv-vector-bits=zvl`.

## Integration Points
These files couple GNU vector shuffles to explicit RVV gather scans and have matching runtime companions for semantic validation.

## Risks
Because the test is scan-based, any backend change that replaces immediate gathers with another equivalent strategy will need test maintenance. The pattern also focuses on consecutive slices, so it does not say anything about arbitrary repeated gathers.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-march=rv64gcv -mabi=lp64d -O3 -mrvv-vector-bits=zvl`. Scan/build signals: scan-assembler-times {\tvrgather\.vi} 2
