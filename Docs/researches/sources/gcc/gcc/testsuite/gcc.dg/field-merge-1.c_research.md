# Research: sources/gcc/gcc/testsuite/gcc.dg/field-merge-1.c

## Purpose
This file is a GCC `gcc.dg` regression test for field-compare merging and packed-aggregate optimization. It validates behavior by executing a small test program under the DejaGnu harness.

## Important APIs/Data Structures
- Macro `vc` drives repeated test cases or expected constants.
- Macro `vi` drives repeated test cases or expected constants.
- Named type `struct TL` is part of the test surface.
- Named type `struct TB` is part of the test surface.
- Function `f()` is a direct compilation or runtime probe.
- Function `main()` is a direct compilation or runtime probe.

## Control Flow
Execution flows through `main`, which drives the semantic check and aborts on a mismatch. A `dg-do run` directive means the compiled program must execute successfully, so control flow matters at runtime.

## Dependencies
- Execution is gated by target predicates, so coverage depends on the active GCC testsuite board and effective-target support.
- Relies on GCC dump-file emission and stable pass naming so the harness can scan optimizer output.
- Relies on assembler text matching, which ties the test to backend spelling and object-format details.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Final scan directives connect the source to GCC dump files or assembler output produced later in the pipeline.
- Runtime checks integrate with the harness by aborting on failure instead of printing diagnostics.

## Risks
- Assembler regexes are backend- and syntax-sensitive, so unrelated codegen cleanup can cause false failures.
- Optimizer-dump expectations are coupled to pass names and internal markers that may drift during refactors.
- Target-specific attributes and layout assumptions make the test sensitive to ABI details and unsupported back ends.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`, `dg-final`.
- Key option lines: `/* { dg-options "-O -save-temps -fdump-tree-optimized" } */`.
- Success depends on matching expected optimizer dump markers after compilation.
- Success depends on regex matches against emitted assembler output.
- A passing run requires the program to exit normally without hitting `abort` or `__builtin_abort`.
