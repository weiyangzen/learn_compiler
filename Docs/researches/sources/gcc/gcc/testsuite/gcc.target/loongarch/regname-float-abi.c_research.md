# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/regname-float-abi.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `regname-float-abi.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It uses a compact set of helper functions to pin one LoongArch lowering choice or ABI edge case. The visible callable surface is asm, test. Scenario-shaping compiler options include -Wno-pedantic -std=gnu90 -mfpu=64.

## Important APIs/data structures
- Function definitions in the file: test.

## Control flow
- Control flow is intentionally trivial because the test exercises parsing and semantic validation of declarations or attributes before any meaningful code generation.
- Named function entry points participating directly in this flow are asm, test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -Wno-pedantic -std=gnu90 -mfpu=64.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.

## Risks
- Diagnostic matching is usually string-based, so wording-only changes can break the test even when compiler behavior is still correct.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -Wno-pedantic -std=gnu90 -mfpu=64.
- Expected diagnostic markers embedded in the source: register double f24 asm("$f24"); /* { dg-warning "register of 'f24' used for multiple global register variables" } */.
