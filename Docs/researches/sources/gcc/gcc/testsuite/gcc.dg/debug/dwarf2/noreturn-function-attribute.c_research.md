# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/dwarf2/noreturn-function-attribute.c

## Purpose
This file is a GCC testsuite case for DWARF debug-info emission. It uses noreturn annotations to keep the stimulus small while forcing the compiler to exercise the `noreturn-function-attribute.c` scenario.

## Important APIs/Data Structures
- Function definitions: __attribute__
- Attributes/keywords under test: __attribute__
- Harness observables: 1 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `while`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- // { dg-do compile }
- // { dg-options "-O -std=c99 -g -dA -gno-strict-dwarf" }
- Post-compile checks: 1 `scan-assembler-times`, 1 `scan-assembler`.
