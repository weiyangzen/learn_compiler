# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fuse-caller-save-xmm.c

## Purpose
This test targets IPA register-allocation behavior (`-fipa-ra`) on x86 under `-O2 -msse2 -mno-avx -fipa-ra -fomit-frame-pointer`. It checks whether caller-save traffic can be avoided while still preserving the dataflow needed by helpers such as `bar, foo`.

## Important APIs/data structures
Locally defined routines: `bar, foo`. Attributes that steer backend behavior: `vector_size (16), noinline`.

## Control flow
The file defines `bar, foo` as a minimal control-flow skeleton. Those routines exist only to make a backend choice visible enough for the DejaGnu scans.

## Dependencies
The file has no meaningful library dependency beyond the compiler, the DejaGnu harness, and the x86 backend options encoded in its directives.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `addpd\t%xmm1, %xmm0, movapd\t%xmm0, %xmm1, movapd\t%xmm0, %xmm2, addpd\t%xmm2, %xmm0, movaps\t%xmm1, \\(%\[re\]?sp\\), movapd\t\\(%\[re\]?sp\\), %xmm1`. Compiler-option integration is explicit through `-O2 -msse2 -mno-avx -fipa-ra -fomit-frame-pointer`.

## Risks
Because the file is intentionally minimal, most maintenance risk sits in hidden assumptions: target feature availability, GCC-specific builtins or attributes, and DejaGnu scan patterns that can become stale as the backend evolves.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -msse2 -mno-avx -fipa-ra -fomit-frame-pointer`. Final checks: `/* { dg-final { scan-assembler-times {addpd\t\.?[Ll]C0.*, %xmm0} 1 { target { { ! ia32 } || nonpic } } } } */, /* { dg-final { scan-assembler-times {movapd\t\.?[Ll]C0.*, %xmm1} 1 { target { ia32 && { ! nonpic } } } } } */, /* { dg-final { scan-assembler-times "addpd\t%xmm1, %xmm0" 1 } } */, /* { dg-final { scan-assembler-times "movapd\t%xmm0, %xmm1" 1 { target { { ! ia32 } || nonpic } } } } */, /* { dg-final { scan-assembler-times "movapd\t%xmm0, %xmm2" 1 { target { ia32 && { ! nonpic } } } } } */, /* { dg-final { scan-assembler-times "addpd\t%xmm2, %xmm0" 1 { target { ia32 && { ! nonpic } } } } } */, and 2 more`.
