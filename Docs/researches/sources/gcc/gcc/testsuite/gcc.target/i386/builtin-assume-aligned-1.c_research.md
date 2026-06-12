# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-assume-aligned-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `movhpd`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_assume_aligned` and `__restrict`.

## Control Flow
For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-O3 -msse2 -mno-avx"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O3 -msse2 -mno-avx"`. Final validation hooks include `{ scan-assembler-not "movhpd"`.
