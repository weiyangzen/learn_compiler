# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-file-scope-1.c

## Purpose
This file is a GCC testsuite case for CTF debug-info emission. It uses struct definitions and references, typedef resolution, array typing or indexing, inline function debug attribution to keep the stimulus small while forcing the compiler to exercise the `ctf-file-scope-1.c` scenario.

## Important APIs/Data Structures
- Function definitions: foo, __attribute__
- Attributes/keywords under test: __attribute__
- Harness observables: 3 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
The file defines 2 function(s). Control flow is still compact, with 2 `return`, which keeps the test focused on emitted metadata rather than runtime behavior.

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
- Post-compile checks: 3 `scan-assembler-times`, 3 `scan-assembler`.
