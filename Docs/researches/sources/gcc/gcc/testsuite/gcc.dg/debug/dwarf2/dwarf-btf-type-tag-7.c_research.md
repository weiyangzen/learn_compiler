# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf-btf-type-tag-7.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses typedef resolution, pointer or function-pointer types, array typing or indexing, type/declaration tag propagation to keep the stimulus small while forcing the compiler to exercise the `dwarf-btf-type-tag-7.c` scenario.

## Important APIs/Data Structures
- Typedef surface: foo
- Top-level objects or constants: typedef int __tag1 foo; foo a; foo __tag2 b
- Attributes/keywords under test: __attribute__
- Harness observables: 4 assembler/tree scan directive(s) look for exact emitted artifacts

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
- Post-compile checks: 4 `scan-assembler-times`, 4 `scan-assembler`.
