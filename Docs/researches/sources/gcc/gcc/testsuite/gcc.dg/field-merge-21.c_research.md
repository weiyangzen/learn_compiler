# Research: sources/gcc/gcc/testsuite/gcc.dg/field-merge-21.c

## Purpose
This file is a GCC `gcc.dg` regression test for field-compare merging and packed-aggregate optimization. It validates behavior by executing a small test program under the DejaGnu harness.

## Important APIs/Data Structures
- Named type `struct S` is part of the test surface.
- Function `foo()` is a direct compilation or runtime probe.
- Function `bar()` is a direct compilation or runtime probe.
- Function `bars()` is a direct compilation or runtime probe.
- Function `baz()` is a direct compilation or runtime probe.
- Function `bazs()` is a direct compilation or runtime probe.

## Control Flow
Execution flows through `main`, which drives the semantic check and aborts on a mismatch. A `dg-do run` directive means the compiled program must execute successfully, so control flow matters at runtime.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Runtime checks integrate with the harness by aborting on failure instead of printing diagnostics.

## Risks
- Target-specific attributes and layout assumptions make the test sensitive to ABI details and unsupported back ends.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`.
- Key option lines: `/* { dg-options "-O2" } */`.
- A passing run requires the program to exit normally without hitting `abort` or `__builtin_abort`.
