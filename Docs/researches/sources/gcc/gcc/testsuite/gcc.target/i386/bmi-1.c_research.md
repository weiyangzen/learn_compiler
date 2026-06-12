# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `andn`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `func_andn32`, `func_andn32_2`, `func_bextr32`, `func_blsi32`, `func_blsi32_2`, `func_blsmsk32`, `func_blsmsk32_2`, and `func_blsr32`. Key builtins/intrinsics: `__andn_u32`, `__bextr_u32`, `__blsi_u32`, `__blsmsk_u32`, `__blsr_u32`, and `__tzcnt_u32`.

## Control Flow
The file flows through `func_andn32`, `func_andn32_2`, `func_bextr32`, `func_blsi32`, and `func_blsi32_2`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `x86intrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -fno-ipa-icf -mbmi "`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -fno-ipa-icf -mbmi "`. Final validation hooks include `{ scan-assembler-times "andn\[^\\n]*eax" 2`, `{ scan-assembler-times "bextr\[ \\t]+\[^\\n]*eax" 2`, `{ scan-assembler-times "blsi\[^\\n]*eax" 2`, and `{ scan-assembler-times "blsmsk\[^\\n]*eax" 2`.
