# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-mov-1.c

## Purpose
This file is a minimal calling-convention and move test for passing LSX vector values as function arguments.

## Important APIs/data structures
It includes `lsxintrin.h`, uses `__m128i`, declares a global `__m128i a`, and declares `extern void bar (__m128i, __m128i);`. There are no explicit LSX arithmetic intrinsics.

## Control flow
`foo` simply calls `bar(a, a)`. The value of the test is in forcing GCC to materialize the global vector and pass two LSX-width arguments under `-mlsx -O2`.

## Dependencies
It depends on `lsxintrin.h` for the public vector type, on LoongArch ABI handling for 128-bit vector arguments, and on optimization not miscompiling the trivial forwarding call.

## Integration points
The file touches the frontend type system, global variable access, register or stack argument passing, and call-lowering for LSX vector objects. It is a thin ABI plumbing test rather than an instruction-selection test.

## Risks
Because there are no assembler checks or runtime checks, this file only contributes value if the testsuite or build machinery treats compile success as meaningful coverage. It can miss subtle ABI register placement bugs unless they manifest as an outright compile or assembler failure elsewhere.

## Test/build signals
The only signal is successful compilation with `-mlsx -O2`. Failure would indicate broken support for `__m128i` argument passing or basic LSX-enabled call lowering.
