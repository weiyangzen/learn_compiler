# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-1.c

## Purpose
This file is a GCC C testsuite case named `asm-hard-reg-1`. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 7 helper/test functions.

## Important APIs/Data Structures
Functions under test: char test_char_from_mem(char *x); short test_short(short x); short test_short_from_mem(short *x); int test_int(int x); int test_int_from_mem(int *x); long test_long(long x); ....

## Control Flow
Defines 7 function(s): test_char_from_mem, test_short, test_short_from_mem, test_int, test_int_from_mem, test_long, test_long_from_mem. Observable branching/iteration constructs: if x1, return x8. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target aarch64*-*-* arm*-*-* i?86-*-* powerpc*-*-* riscv*-*-* s390*-*-* x86_64-*-* } } */ | /* { dg-final { scan-assembler-times "foo\tx4" 8 { target { aarch64*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\tr4" 8 { target { arm*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t%cl" 2 { target x86 } } } */ | /* { dg-final { scan-assembler-times "foo\t%cx" 2 { target x86 } } } */ | /* { dg-final { scan-assembler-times "foo\t%ecx" 4 { target { x86 && ilp32 } } } } */ | /* { dg-final { scan-assembler-times "foo\t%ecx" 2 { target { x86 && lp64 } } } } */ | /* { dg-final { scan-assembler-times "foo\t%rcx" 2 { target { x86 && lp64 } } } } */ | .... Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=10, target-requirements=0, option-blocks=0, skip-rules=0.
