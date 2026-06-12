# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bmi-bextr-6.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `link_error`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `main`. Key builtins/intrinsics: `__bextr_u32`, `__bextr_u64`, and `__x86_64__`.

## Control Flow
The file flows through `main`. `main` drives the assertions directly and aborts or exits based on the observed behavior. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `x86intrin.h`. Key compiler flags come from DejaGnu options such as `"-O2 -mbmi -fdump-tree-optimized"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `x86intrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
Dump-based assertions are sensitive to optimizer phase changes and dump formatting churn.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -mbmi -fdump-tree-optimized"`. Final validation hooks include `{ scan-tree-dump-not "link_error" "optimized"`.
