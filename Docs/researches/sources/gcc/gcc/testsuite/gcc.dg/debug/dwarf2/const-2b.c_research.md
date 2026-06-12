# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/const-2b.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses typedef resolution to keep the stimulus small while forcing the compiler to exercise the `const-2b.c` scenario.

## Important APIs/Data Structures
- Function declarations only: __attribute__
- Top-level objects or constants: static FloatVect Foo = { 250000000.0, 0.0, 0.0, 0.0 }
- Attributes/keywords under test: __attribute__
- Harness observables: 1 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile { target i?86-*-* x86_64-*-* } } */
- /* { dg-options "-O -gdwarf -dA -msse" } */
- /* { dg-do compile { target i?86-*-* x86_64-*-* } } */
- Post-compile checks: 1 `scan-assembler`.
