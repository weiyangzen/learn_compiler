# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-forward-1.c

## Purpose
This file is a GCC testsuite case for CTF debug-info emission. It uses struct definitions and references, union layout or access, typedef resolution, array typing or indexing to keep the stimulus small while forcing the compiler to exercise the `ctf-forward-1.c` scenario.

## Important APIs/Data Structures
- Named types: struct __locale_struct, struct __locale_data, struct __inter_struct, union __inter_data
- Typedef surface: locale_t, inter_t
- Top-level objects or constants: typedef __locale_t locale_t; locale_t loc; typedef __inter_t inter_t; inter_t inter
- Harness observables: 3 assembler/tree scan directive(s) look for exact emitted artifacts

## Control Flow
There is no meaningful runtime path. The file relies on declarations, definitions, or initializers at file scope so the compiler must encode the targeted language construct in diagnostics or debug info.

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
