# Research: sources/gcc/gcc/testsuite/gcc.dg/delay-slot-2.c

## Purpose
This file is a GCC testsuite case for backend delay-slot handling. It uses enum declarations, struct definitions and references, union layout or access, pointer or function-pointer types to keep the stimulus small while forcing the compiler to exercise the `delay-slot-2.c` scenario.

## Important APIs/Data Structures
- Named types: enum decision_type, struct decision_test, enum routine_type
- Function definitions: write_cond
- Function declarations only: printf, print_c_condition, print_host_wide_int, __builtin_unreachable
- Harness observables: 1 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 1 function(s). Control flow is still compact, with 1 `switch`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets DWARF/debug emission, so its real integration point is the front-end to debug-writer pipeline rather than program execution.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-g -O2" } */
- Post-compile checks: 1 `scan-assembler`.
