# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-memchr.c

## Purpose
Testsuite role: `compile`. It checks that GCC folds single-element `memchr` calls into constants early enough that the assertion macro disappears from the dump.

## Important APIs/Data Structures
Defined functions: test_wide. Notable data/layout artifacts: typedefs size_t, wchar_t; macros A. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: test_wide. Control-flow keywords seen: if=1, else=1.

## Dependencies
Calls or references libc-style entry points such as abort, memchr, printf. Harness dependencies: dg-options=-O1 -Wall -fshort-wchar -fdump-tree-optimized.

## Integration Points
It integrates with middle-end builtin folding by scanning GIMPLE, release-SSA, or optimized dumps for the presence or absence of assertion/folding artifacts.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O1 -Wall -fshort-wchar -fdump-tree-optimized. Final checks: scan-tree-dump-not "abort" "optimized".
