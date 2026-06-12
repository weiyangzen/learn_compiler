# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-3.c

## Purpose
This file is a GCC C testsuite case named `asm-3`. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `f`.

## Important APIs/Data Structures
Functions under test: void f().

## Control Flow
Defines 1 function(s): f. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "" } */ | /* { dg-final { scan-assembler "foo%%bar" } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=1, target-requirements=0, option-blocks=1, skip-rules=0.
