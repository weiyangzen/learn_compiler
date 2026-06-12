# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx_vbroadcastf128.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `vpermpd`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `foo`. Key builtins/intrinsics: `__restrict`.

## Control Flow
The file flows through `foo`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-march=x86-64-v3 -O3"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-march=x86-64-v3 -O3"`. Final validation hooks include `{ scan-assembler-not "vpermpd"` and `{ scan-assembler {(?n)vbroadcastf(?:128|64x2)`.
