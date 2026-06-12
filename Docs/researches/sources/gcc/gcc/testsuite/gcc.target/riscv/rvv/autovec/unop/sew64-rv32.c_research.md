# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/sew64-rv32.c

## Purpose
Validates a narrow but important RV32 case: vectorized unary float-to-int64 conversion where the destination element width is wider than XLEN. It specifically checks that `__builtin_llrintf` remains correct for infinities and NaN under RV32GCV.

## Important APIs/Data Structures
The file relies on helper macros from `test-math.h`, especially `TEST_UNARY_CALL_CVT`, `TEST_INIT_CVT`, `TEST_ASSERT`, and `RUN_TEST_CVT`. Key data structures are the global arrays `in`, `out`, and `ref` sized by `ARRAY_SIZE=128`.

## Control Flow
Static macro expansions create one conversion kernel and one assertion helper. Three initializer instances populate the input/reference arrays with +Inf, -Inf, and NaN edge cases. `main` then runs the conversion three times and compares vectorized results to the precomputed references.

## Dependencies
Headers/includes: `stdint-gcc.h`, `test-math.h`. Key test options: `-march=rv32gcv -mabi=ilp32d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`.

## Integration Points
The file delegates almost all mechanics to `test-math.h` and uses DejaGnu compile flags `-march=rv32gcv -mabi=ilp32d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math` to force RV32 vectorization with fast-math enabled.

## Risks
This test bakes in expected values for exceptional conversions, including a sentinel for NaN. If GCC, libgcc, or target exception-handling rules change, the failure may reflect ABI or rounding policy drift rather than the RVV vectorizer itself.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-march=rv32gcv -mabi=ilp32d -O3 -ftree-vectorize -fno-vect-cost-model -ffast-math`. Scan/build signals: No explicit dg-final scan appears in the file.
