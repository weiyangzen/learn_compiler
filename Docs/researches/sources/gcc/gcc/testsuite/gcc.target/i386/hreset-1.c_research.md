# Research: sources/gcc/gcc/testsuite/gcc.target/i386/hreset-1.c

## Purpose
This compile-only intrinsic test verifies that `_hreset` lowers to the dedicated `hreset` instruction and consumes its operand in the expected integer register.

## Important APIs/data structures
Locally defined routines: `foo`. Included support comes from `<immintrin.h>`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Source-level dependencies: `<immintrin.h>`. Externally provided symbols or callbacks: `_hreset`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `eax, hreset\[ \\t\]+\[\$\]\?0`. Compiler-option integration is explicit through `-O2 -mhreset`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -mhreset`. Final checks: `/* { dg-final { scan-assembler-times "eax" 1 } } */, /* { dg-final { scan-assembler-times "hreset\[ \\t\]+\[\$\]\?0" 1 } } */`.
