# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-b.c

## Purpose
Test to make sure that inline-asm causes the tree optimizers to get the V_MAY_DEFs and clobber memory. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: void foo(unsigned short *p); int bar(void); int main(void). File-scope objects or static assertions: unsigned short v = 0x0300. External interfaces referenced: extern void abort (void).

## Control Flow
Defines 3 function(s): foo, bar, main. Observable branching/iteration constructs: if x2, return x2. Notable operations in the exercised path: abort, inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run  { target powerpc*-*-* i?86-*-* x86_64-*-* } } */ | /* { dg-options "-O1" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
