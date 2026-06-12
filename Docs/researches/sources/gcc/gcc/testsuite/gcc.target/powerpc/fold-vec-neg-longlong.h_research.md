# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-neg-longlong.h

## Purpose
This header carries the shared function body for the paired Power8/Power9 negation tests. The real purpose is to let wrapper `.p8.c` and `.p9.c` files reuse the same `vec_neg` source while asserting different instruction selection expectations.

## Important APIs/Data Structures
`vec_neg`, `vector signed long long`, `test3`

## Control Flow
The header has no standalone test driver. It exposes a single shared helper function that the `.p8.c` and `.p9.c` wrappers include, then those wrappers contribute the architecture-specific scan expectations.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mvsx -O2" } */`; `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`.

## Integration Points
This header is consumed by `fold-vec-neg-longlong.p8.c` and `fold-vec-neg-longlong.p9.c`, so its integration point is a shared source body reused under different CPU-specific expectations. The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction.

## Risks
CPU-specific expectations can fail when newer processors intentionally choose different but equivalent instructions. Because this is shared include content, a change here can silently affect multiple wrapper tests at once.

## Test/Build Signals
Mode: `/* { dg-do compile } */`.
