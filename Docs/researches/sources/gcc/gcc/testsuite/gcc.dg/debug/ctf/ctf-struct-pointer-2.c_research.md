# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-struct-pointer-2.c

## Purpose
This file is a GCC testsuite case for CTF debug-info emission. It uses struct definitions and references, pointer or function-pointer types, array typing or indexing to keep the stimulus small while forcing the compiler to exercise the `ctf-struct-pointer-2.c` scenario.

## Important APIs/Data Structures
- Named types: struct foo
- Function definitions: baz
- Top-level objects or constants: struct foo; struct foo *a_foo
- Harness observables: 1 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 1 function(s) and each body is essentially straight-line, using the declarations solely to force compilation and debug emission.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Targets the CTF back end by compiling with `-gctf`, often plus `-dA` so assembler sections can be scanned.

## Risks
- Exact `scan-assembler` or related checks are brittle if GCC renames sections, changes formatting, or emits semantically equivalent debug records differently.
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O0 -gctf -dA" } */
- Post-compile checks: 1 `scan-assembler-times`, 1 `scan-assembler`.
