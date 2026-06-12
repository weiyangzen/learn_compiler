# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-mov-2.c

## Purpose
This file checks a simple producer-to-store path for LSX vector values, specifically returning a vector from one call and storing it with an LSX intrinsic.

## Important APIs/data structures
It includes `lsxintrin.h`, declares `extern __m128i bar (void);`, `extern int *p;`, and uses the intrinsic `__lsx_vst` to store a 128-bit vector to memory with offset `0`.

## Control flow
`foo` calls `bar()`, then immediately stores the result to `(void *)p` via `__lsx_vst`. There are no loops or conditionals; the test forces GCC to handle vector return values and LSX memory-store lowering in one short path.

## Dependencies
The test depends on the intrinsic header, LSX store builtin expansion, pointer conversion handling, and ABI support for an `__m128i` return value.

## Integration points
It spans function return lowering, temporary vector value handling, and the LSX memory operation interface exposed by `__lsx_vst`. This makes it a small integration test for value movement rather than arithmetic semantics.

## Risks
Like `lsx-mov-1.c`, there is no runtime oracle or assembler regexp. The test mainly guards against compile-time regressions and gross lowering failures. Subtle store-alignment or ABI bugs could survive if they still compile.

## Test/build signals
The file passes if it compiles successfully with `-mlsx -O2`. Any failure points to broken handling of LSX vector returns, intrinsic call expansion, or vector-to-memory movement.
