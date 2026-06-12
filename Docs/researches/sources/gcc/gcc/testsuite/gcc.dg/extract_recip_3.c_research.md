# Research: sources/gcc/gcc/testsuite/gcc.dg/extract_recip_3.c

## Purpose
This file is a GCC `gcc.dg` regression test for reciprocal extraction optimization. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Function `extract_square()` is a direct compilation or runtime probe.
- Function `extract_recip()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. The interesting path is the optimizer pipeline: source constructs are compiled, dumps are emitted, and the harness scans for expected transform markers.

## Dependencies
- Relies on GCC dump-file emission and stable pass naming so the harness can scan optimizer output.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Final scan directives connect the source to GCC dump files or assembler output produced later in the pipeline.

## Risks
- Optimizer-dump expectations are coupled to pass names and internal markers that may drift during refactors.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`, `dg-final`.
- Key option lines: `/* { dg-options "-Ofast -fdump-tree-optimized-raw" } */`.
- Success depends on matching expected optimizer dump markers after compilation.
