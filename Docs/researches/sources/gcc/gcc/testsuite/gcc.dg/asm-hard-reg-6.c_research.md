# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-6.c

## Purpose
Test multiple alternatives. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `test_reg_mem`.

## Important APIs/Data Structures
Functions under test: void test_reg_mem(int x, long long *y).

## Control Flow
Defines 1 function(s): test_reg_mem. Observable branching/iteration constructs: if x1. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target aarch64*-*-* arm*-*-* i?86-*-* powerpc*-*-* riscv*-*-* s390*-*-* x86_64-*-* } } */ | /* { dg-options "-O2" } */ | /* { dg-final { scan-assembler-times "foo\tx1,x3" 1 { target { aarch64*-*-* } } } } */ | /* { dg-final { scan-assembler-times "bar\tx2,\\\[x1\\\]" 1 { target { aarch64*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\tr1,r3" 1 { target { arm*-*-* } } } } */ | /* { dg-final { scan-assembler-times "bar\tr2,\\\[r1\\\]" 1 { target { arm*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t4\\(%esp\\),%ecx" 1 { target { { i?86-*-* x86_64-*-* } && { ia32 } } } } } */ | /* { dg-final { scan-assembler-times "bar\t%ebx,\\(%eax\\)" 1 { target { { i?86-*-* x86_64-*-* } && { ia32 } } } } } */ | .... Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=16, target-requirements=0, option-blocks=1, skip-rules=0.
