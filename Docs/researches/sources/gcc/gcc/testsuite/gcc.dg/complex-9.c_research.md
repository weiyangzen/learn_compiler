# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-9.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-9.c`. Its primary harness contract is compile under DejaGnu. The visible executable or macro entry surface centers on foo, __. Inline options further shape the scenario with -O2 -ffast-math -fdump-tree-cplxlower.

## Important APIs/data structures
- Function-like entry points or invoked helpers: foo, __.
- File-scope objects or declarative anchors: b.

## Control flow
Interesting behavior is reached through foo, __. Visible control constructs include 1 `return`.

## Dependencies
The file is largely self-contained and depends mainly on the GCC front end plus DejaGnu harness processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -ffast-math -fdump-tree-cplxlower. `dg-require-effective-target` appears 1 time(s) to gate or post-process the testcase. `dg-final` appears 1 time(s) to gate or post-process the testcase. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-9.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Target gating indicates backend, ABI, or environment sensitivity.

## Test/build signals
Build/test signal summary: 13 source lines, 328 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 1 `dg-require-effective-target` markers, 1 `dg-final` markers, directive-driven gcc.dg coverage.
