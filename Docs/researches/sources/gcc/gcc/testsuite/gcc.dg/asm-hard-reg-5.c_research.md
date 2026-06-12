# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-5.c

## Purpose
This file is a GCC C testsuite case named `asm-hard-reg-5`. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `test_from_mem`.

## Important APIs/Data Structures
Functions under test: V test_from_mem(V *x). Type aliases: typedef int V __attribute__ ((vector_size (4 * sizeof (int)))).

## Control Flow
Defines 1 function(s): test_from_mem. Observable branching/iteration constructs: if x1, return x2. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU attributes, GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target { { aarch64*-*-* powerpc64*-*-* riscv64-*-* s390*-*-* } || { { i?86-*-* x86_64-*-* } && { ! ia32 } } } } } */ | /* { dg-final { scan-assembler-times "foo\tv20" 2 { target { aarch64*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t5" 2 { target { powerpc64*-*-* } } } } */ | /* { dg-additional-options "-march=rv64imv" { target riscv64-*-* } } */ | /* { dg-final { scan-assembler-times "foo\tv5" 2 { target { riscv*-*-* } } } } */ | /* { dg-require-effective-target s390_mvx { target s390*-*-* } } */ | /* { dg-final { scan-assembler-times "foo\t%v5" 2 { target s390*-*-* } } } */ | /* { dg-final { scan-assembler-times "foo\t%xmm9" 2 { target { x86_64-*-* } } } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=5, target-requirements=1, option-blocks=1, skip-rules=0.
