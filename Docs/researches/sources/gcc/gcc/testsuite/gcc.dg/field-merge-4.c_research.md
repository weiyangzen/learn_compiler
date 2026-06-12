# Research: sources/gcc/gcc/testsuite/gcc.dg/field-merge-4.c

## Purpose
This file is a GCC `gcc.dg` regression test for field-compare merging and packed-aggregate optimization. It validates behavior by executing a small test program under the DejaGnu harness.

## Important APIs/Data Structures
- Macro `vc` drives repeated test cases or expected constants.
- Macro `vs` drives repeated test cases or expected constants.
- Macro `vi` drives repeated test cases or expected constants.
- Named type `struct T1` is part of the test surface.
- Named type `struct T2` is part of the test surface.
- Function `f()` is a direct compilation or runtime probe.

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
- Key option lines: `/* { dg-options "-O" } */`.
- A passing run requires the program to exit normally without hitting `abort` or `__builtin_abort`.
