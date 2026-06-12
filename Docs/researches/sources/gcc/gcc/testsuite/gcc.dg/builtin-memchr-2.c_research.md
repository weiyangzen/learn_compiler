# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-memchr-2.c

## Purpose
Testsuite role: `compile`. It checks that GCC folds single-element `memchr` calls into constants early enough that the assertion macro disappears from the dump.

## Important APIs/Data Structures
Defined functions: test_memchr_cst_char. Notable data/layout artifacts: typedefs size_t, wchar_t; macros A. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: test_memchr_cst_char.

## Dependencies
Calls or references libc-style entry points such as abort, memchr, printf. Harness dependencies: dg-options=-O0 -Wall -fdump-tree-gimple.

## Integration Points
It integrates with middle-end builtin folding by scanning GIMPLE, release-SSA, or optimized dumps for the presence or absence of assertion/folding artifacts.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O0 -Wall -fdump-tree-gimple. Final checks: scan-tree-dump-not "abort" "gimple".
