# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-16.c

## Purpose
This compile-only SSE test checks that loading an unaligned four-float array into a vector inside a struct-with-anonymous-union compiles correctly at `-O0`.

## Important APIs/Data Structures
The central types are `__vr`, a 16-byte float vector, and `struct vector`, which contains an anonymous union of the vector and a float array. The important builtin is `__builtin_ia32_loadups`.

## Control Flow
`doit` populates a local float array `f` with four values, declares `struct vector v`, and assigns `v.v = __builtin_ia32_loadups(f)`. There is no runtime use of `v`; the test is about front-end and builtin acceptance for this aggregate layout.

## Dependencies
It depends on SSE support and GCC handling of anonymous unions plus vector builtins.

## Integration Points
This is a small compile regression focused on builtin typing and lvalue handling rather than on emitted instruction shape.

## Risks
The code is intentionally minimal, so it may not catch optimization-time issues. It mostly guards against parsing or RTL expansion failures at `-O0`.

## Test/Build Signals
Success is compile-only completion with `-O0 -msse`.
