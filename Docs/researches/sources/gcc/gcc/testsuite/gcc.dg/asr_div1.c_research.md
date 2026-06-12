# Research: sources/gcc/gcc/testsuite/gcc.dg/asr_div1.c

## Purpose
Test division by const int generates only one shift. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: static NOINLINE int f2(int n); int main(). External interfaces referenced: extern void abort (void).

## Control Flow
Defines 2 function(s): f2, main. Observable branching/iteration constructs: if x4, return x3. Notable operations in the exercised path: abort.

## Dependencies
Compiler-specific dependencies: GNU attributes. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Success is partly defined by post-compilation dump or assembly scans, so generated output shape is part of the contract. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. Output-scan based assertions can fail on harmless code-generation refactors because they depend on stable textual dumps.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */ | /* { dg-options "-O2 -fdump-rtl-combine-all" } */ | /* { dg-options "-O2 -fdump-rtl-combine-all -mtune=cortex-a53" { target aarch64*-*-* } } */ | /* { dg-require-effective-target int32plus } */ | /* { dg-final { scan-rtl-dump "\\(set \\(subreg:DI \\(reg:SI" "combine" { target aarch64*-*-* } } } */ | /* { dg-final { scan-rtl-dump "\\(ashiftrt:DI \\(reg:DI" "combine" { target aarch64*-*-* } } } */ | /* { dg-final { scan-rtl-dump "\\(const_int 35 " "combine" { target aarch64*-*-* } } } */ | /* { dg-final { scan-rtl-dump "\\(const_int 36 " "combine" { target aarch64*-*-* } } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=4, target-requirements=1, option-blocks=2, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
