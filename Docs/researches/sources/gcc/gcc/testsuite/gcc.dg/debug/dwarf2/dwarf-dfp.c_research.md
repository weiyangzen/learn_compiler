# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/dwarf-dfp.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses a minimized declaration or code-generation scenario to keep the stimulus small while forcing the compiler to exercise the `dwarf-dfp.c` scenario.

## Important APIs/Data Structures
- Function definitions: foo
- Attributes/keywords under test: _Decimal32, _Decimal64, _Decimal128
- Harness observables: 4 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O0 -gdwarf -dA" } */
- /* { dg-require-effective-target dfp } */
- Post-compile checks: 4 `scan-assembler`.
