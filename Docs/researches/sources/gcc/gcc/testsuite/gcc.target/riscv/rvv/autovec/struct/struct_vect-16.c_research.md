# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect-16.c

## Purpose
This compile-only file checks a simplified struct-load pattern that increments `dest[i]` by the first field of an interleaved record with stride 2.

## Important APIs/Data Structures
The local API is the `TEST_LOOP`/`TEST` macro pair that emits four functions covering `int8_t`, `uint16_t`, `float`, and `double`. Depending on the variant, the trip count is either fixed by local `N` or provided as a runtime `int n` parameter.

## Control Flow
Each generated function is one loop over `i` that performs `dest[i] += src[i * 2]`. That shape is small enough to isolate a single segmented-load extraction pattern without the complexity of the larger `f*`/`g*` families.

## Dependencies
It depends only on `stdint-gcc.h` plus the scalable RVV compile options. There are no local helper includes in these direct variants.

## Integration Points
This file belongs to the second half of the `struct_vect` family, where compile and run files focus on direct accumulation from one extracted field rather than full deinterleave/interleave transforms.

## Risks
Because the source is so small, the tests are very sensitive to backend transformation choices. The runtime-count forms additionally rely on correct zero-trip and short-tail handling.

## Test/Build Signals
The file asserts its contract through signals such as `dg-do compile`, `-std=c99 -march=rv64gcv_zvfh -mabi=lp64d -mrvv-vector-bits=scalable -fno-vect-cost-model`, `assembler vlseg2e8.v x1`, `assembler vlseg2e16.v x1`, `assembler vlseg2e32.v x1`, `assembler vlseg2e64.v x1`.
