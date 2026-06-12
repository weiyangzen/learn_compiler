# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-1.c

## Purpose
This compile-only SSE regression checks that two `_mm_loadl_pi` operations are implemented without redundant `movaps` copies.

## Important APIs/Data Structures
The key type is `vector4_t`, a union of integer, float, and `__m128` views. `swizzle` uses `__builtin_assume_aligned` and `_mm_loadl_pi`.

## Control Flow
`swizzle` treats `a` as an aligned `__m64*`, then loads the low halves of two XMM vectors from `t` and `t + 1`. GCC should lower each update directly with `movlps`. The final directives forbid `movaps` and require `movlps`.

## Dependencies
It depends on `<xmmintrin.h>` and SSE code generation.

## Integration Points
This is a code-quality regression around intrinsic lowering and redundant register-copy elimination.

## Risks
The assembler expectations encode one preferred lowering strategy. Another correct sequence could trip the test if it uses different mnemonics.

## Test/Build Signals
Success is compile-only with `movlps` present and no `movaps`.
