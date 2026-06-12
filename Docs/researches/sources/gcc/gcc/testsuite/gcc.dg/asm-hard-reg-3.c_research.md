# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-3.c

## Purpose
This file is a GCC C testsuite case named `asm-hard-reg-3`. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
The visible API surface is minimal: the harness directives and a compact test entrypoint are the main contract in this file.

## Control Flow
Observable branching/iteration constructs: if x1. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target { { aarch64*-*-* powerpc64*-*-* riscv64-*-* s390*-*-* x86_64-*-* } && int128 } } } */ | /* { dg-options "-O2" } get rid of -ansi since we use __int128 */ | /* { dg-final { scan-assembler-times "foo\tx4" 1 { target { aarch64*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t5" 1 { target { powerpc*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\tt5" 1 { target { riscv*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t%r4" 1 { target { s390*-*-* } } } } */ | /* { dg-final { scan-assembler-times "foo\t%xmm0" 1 { target { x86_64-*-* } } } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=5, target-requirements=0, option-blocks=1, skip-rules=0.
