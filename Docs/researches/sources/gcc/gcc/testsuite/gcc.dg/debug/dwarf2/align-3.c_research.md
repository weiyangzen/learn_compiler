# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/align-3.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses typedef resolution, alignment-sensitive debug metadata to keep the stimulus small while forcing the compiler to exercise the `align-3.c` scenario.

## Important APIs/Data Structures
- Typedef surface: int_t, i_t
- Top-level objects or constants: typedef int int_t; i_t i
- Attributes/keywords under test: __attribute__, __aligned__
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
- // { dg-do compile }
- // { dg-options "-O -g -dA -gno-strict-dwarf" }
- // { dg-additional-options "-fno-common" { target hppa*-*-hpux* } }
- // { dg-additional-options "-fno-common" { target hppa*-*-hpux* } }
- Post-compile checks: 1 `scan-assembler-times`, 1 `scan-assembler`.
