# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf-btf-decl-tag-4.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses array typing or indexing, type/declaration tag propagation to keep the stimulus small while forcing the compiler to exercise the `dwarf-btf-decl-tag-4.c` scenario.

## Important APIs/Data Structures
- Top-level objects or constants: int foo __tag1; int foo __tag2; int bar __tag3; int bar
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
- /* { dg-options "-gdwarf -dA" } */
- Post-compile checks: 2 `scan-assembler-times`, 2 `scan-assembler`.
