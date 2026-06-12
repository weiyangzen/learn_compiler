# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-4.c

## Purpose
This file is a GCC C testsuite case named `asm-hard-reg-4`. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: float test_float_from_mem(float *x); double test_double(double x); double test_double_from_mem(double *x).

## Control Flow
Defines 3 function(s): test_float_from_mem, test_double, test_double_from_mem. Observable branching/iteration constructs: if x1, return x4. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target aarch64*-*-* arm*-*-* i?86-*-* powerpc*-*-* riscv*-*-* s390*-*-* x86_64-*-* } } */ | /* { dg-additional-options "-msse2" { target i?86-*-* x86_64-*-* } } */ | /* { dg-final { scan-assembler-times "foo\tv5" 4 { target { aarch64*-*-* } } } } */ | /* { dg-additional-options "-mcpu=unset -march=armv7-a+fp -mfloat-abi=hard" { target arm*-*-* } } */ | /* { dg-final { scan-assembler-times "foo\ts10" 4 { target { arm*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t5" 4 { target { powerpc*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\tfa5" 4 { target { rsicv*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t%f5" 4 { target { s390*-*-* } } } } */ | .... Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=6, target-requirements=0, option-blocks=2, skip-rules=0.
