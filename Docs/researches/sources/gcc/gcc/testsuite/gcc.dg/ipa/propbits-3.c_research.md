# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/propbits-3.c

## Purpose
This testcase is compiled to probe GCC behavior around `propbits-3.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state.

## Important APIs/Data Structures
- function `__attribute__((noinline)) static int f(int x)`
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fno-early-inlining -fdump-ipa-cp" }`, which enables the pass, dump stream, or target mode under test.
- External functions `f2` must resolve from the runtime or companion translation units.
- External objects `limit` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-final { scan-ipa-dump-not "Adjusting mask for" "cp" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fno-early-inlining -fdump-ipa-cp" }`.
