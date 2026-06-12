# Research: sources/gcc/gcc/testsuite/gcc.dg/autopar/reduc-2char.c

## Purpose

This file is a compile-only regression test for GCC's automatic loop parallelization reduction. It validates whether loop-parallelization decisions preserve program semantics and whether the expected optimization dump markers appear.

## Important APIs/Data Structures

- Functions and entry points: `main1`, `__attribute__`, `main`.

- Important data structures and declarations: top-level objects `signed char b[N] = {1,2,3,6,8,10,12,14,16,18,20,22,24,26,28,30}`, `signed char c[N] = {1,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15}`, `int i`, `signed char diff = 2`, `signed char max = x`, `signed char min = x`, macros `N`, `DIFF`.

- Compiler-facing APIs/features: attributes `noinline`, `optimize`, driver options `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `main1`, `__attribute__`, `main`. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: `<stdarg.h>`, `<stdlib.h>`.

- Compiler flags/directives: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

- Feature dependencies: attributes `noinline`, `optimize`, tree-parloops dump files and the loop-parallelization runtime.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- The middle-end parloops pipeline is central here, especially legality analysis, reduction recognition, profitability decisions, and dump emission.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

- Loop-parallelization tests can become target- or cost-model-sensitive if profitability heuristics or runtime availability change.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x4.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
