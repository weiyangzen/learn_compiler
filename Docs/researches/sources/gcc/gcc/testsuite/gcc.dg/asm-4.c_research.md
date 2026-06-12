# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-4.c

## Purpose
"p" modifier can't be used to generate a valid memory address with ILP32. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main().

## Control Flow
Defines 1 function(s): main. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "" } */ | /* { dg-skip-if "" { aarch64*-*-* && ilp32 } } */ | /* { dg-skip-if "'p' is not supported for GCN" { amdgcn-*-* } } */ | /* { dg-final { scan-assembler {test0 X(.*)Y\1Z} } } */ | /* { dg-final { scan-assembler {test1 X(.*)Y\1Z} } } */ | /* { dg-final { scan-assembler {test2 X(.*)Y\1Z} } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=3, target-requirements=0, option-blocks=1, skip-rules=2.
