# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap16-run-0.c

## Purpose
This runtime harness validates 16-bit byte swap over several constant patterns. It complements the compile-only bswap file by checking actual results instead of just instruction shape.

## Important APIs/Data Structures
It declares global arrays `in`, `out`, and `ref` of size `ARRAY_SIZE = 128`. The substantive helper APIs are macro-generated through the unlisted `test-math.h`: `TEST_UNARY_CALL`, `TEST_ASSERT`, `TEST_INIT`, and `RUN_TEST`.

## Control Flow
The file predefines six input/reference pairs with `TEST_INIT`, then `main()` runs six test cases through `RUN_TEST`. Each case applies the tested builtin across the whole array and compares against the prepared reference buffer.

## Dependencies
It includes `stdint-gcc.h` and the unlisted helper `test-math.h`. The latter is outside the allowed source list, so only its use-site contract is described here.

## Integration Points
This runtime file is the semantic partner of `bswap16-0.c` and uses the same unary-call macro family as several other GCC math/unary tests.

## Risks
Because the harness is macro-based and the helper is unlisted, the exact per-case loop structure is inferred rather than inspected. Coverage is also limited to six chosen constants rather than randomized or exhaustive 16-bit space.

## Test/Build Signals
The runtime and build signals are `dg-do run { target { riscv_v`, `-std=c99 -O3 -ftree-vectorize -fno-vect-cost-model`.
