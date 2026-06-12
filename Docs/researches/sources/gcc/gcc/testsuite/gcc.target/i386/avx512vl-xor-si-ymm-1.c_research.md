# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-xor-si-ymm-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `vpxord`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Key builtins/intrinsics: `__m256i`. Important vector or mask types: `__m256i`. Important preprocessor knobs: `SCALAR` = `int`.

## Control Flow
For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `avx512-binop-1.h`. Key compiler flags come from DejaGnu options such as `"-mavx512vl -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `avx512-binop-1.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavx512vl -O2"`. Final validation hooks include `{ scan-assembler-times "vpxord\[ \\t\]+\\(%(?:eax|rdi|edi)\\)\\\{1to\[1-8\]+\\\` and `{ scan-assembler-not "vpbroadcastd\[^\n\]*%ymm\[0-9\]+"`.
