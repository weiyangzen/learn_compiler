# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/sso-3.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses struct definitions and references, typedef resolution, array typing or indexing, type/declaration tag propagation to keep the stimulus small while forcing the compiler to exercise the `sso-3.c` scenario.

## Important APIs/Data Structures
- Named types: struct reverse, struct native
- Typedef surface: int_t, short_t
- Top-level objects or constants: typedef int int_t; typedef short short_t; struct reverse R; struct native N
- Attributes/keywords under test: __attribute__
- Harness observables: 2 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-gdwarf-3 -dA" } */
- Post-compile checks: 2 `scan-assembler-times`, 2 `scan-assembler`.
