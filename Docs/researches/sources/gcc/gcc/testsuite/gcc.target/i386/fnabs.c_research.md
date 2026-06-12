# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fnabs.c

## Purpose
This compile-only math builtin test checks that x86 lowers absolute-value operations with bitwise sign-clearing instructions rather than more expensive arithmetic sequences.

## Important APIs/data structures
Locally defined routines: `testf, test, testq`. Compiler builtins: `__builtin_fabsf, __builtin_fabs, __builtin_fabsq`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Compiler-provided operations under test: `__builtin_fabsf, __builtin_fabs, __builtin_fabsq`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `\tv?orp\[sd\]\[ \t\], \tv?por\[ \t\]`. Compiler-option integration is explicit through `-O2 -msse2 -mfpmath=sse`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -msse2 -mfpmath=sse`. Final checks: `/* { dg-final { scan-assembler-times "\tv?orp\[sd\]\[ \t\]" 2 } } */, /* { dg-final { scan-assembler-times "\tv?por\[ \t\]" 1 } } */`.
