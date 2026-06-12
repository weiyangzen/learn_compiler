# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-3.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `tzcntw`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `func_tzcnt16` and `func_tzcnt16_2`. Key builtins/intrinsics: `__tzcnt_u16`.

## Control Flow
The file flows through `func_tzcnt16` and `func_tzcnt16_2`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `x86intrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi "`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -mbmi "`. Final validation hooks include `{ scan-assembler-times "tzcntw\[^\\n]*%?ax" 2`.
