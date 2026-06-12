# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bitwise_mask_op-3.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises PR regression test for target/88808. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `foo_orb`, `foo_xorb`, `foo_andb`, and `foo_andnb`. Key builtins/intrinsics: `__m512i`, `__mmask8`, and `_mm512_cmp_epi64_mask`. Important vector or mask types: `__m512i` and `__mmask8`.

## Control Flow
The file flows through `foo_orb`, `foo_xorb`, `foo_andb`, and `foo_andnb`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-mavx512bw -mavx512dq -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavx512bw -mavx512dq -O2"`. Final validation hooks include `{ scan-assembler-times "korb\[\t \]" "1" { xfail *-*-*` and `{ scan-assembler-times "kxorb\[\t \]" "1" { xfail *-*-*`.
