# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/inline6.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses array typing or indexing, type/declaration tag propagation, inline function debug attribution to keep the stimulus small while forcing the compiler to exercise the `inline6.c` scenario.

## Important APIs/Data Structures
- Function definitions: third, second, first, main
- Top-level objects or constants: volatile int *a
- Harness observables: 7 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 4 function(s). Control flow is still compact, with 1 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O -g3 -gdwarf-5 -gno-strict-dwarf -dA -fgnu89-inline -gno-as-loc-support" } */
- Post-compile checks: 7 `scan-assembler-times`, 7 `scan-assembler`.
