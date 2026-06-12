# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-names.c

## Purpose
The name specified by an asm("...") suffix on a declaration is not to have an underscore prefixed, even if normal symbols are. Problem reported by Krister Walfridsson <cato@df.lth.se>. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main(void). External interfaces referenced: extern void frobnicate (void) asm ("___frob14").

## Control Flow
Defines 1 function(s): main. Observable branching/iteration constructs: return x1. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: compile. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fleading-underscore" } */ | /* { dg-final { scan-assembler-not "____frob14" } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=1, target-requirements=0, option-blocks=1, skip-rules=0.
