# Research: sources/gcc/gcc/testsuite/gcc.dg/autopar/uns-outer-5.c

## Purpose

This file is a compile-only regression test for GCC's automatic loop parallelization of outer loops. It validates whether loop-parallelization decisions preserve program semantics and whether the expected optimization dump markers appear.

## Important APIs/Data Structures

- Functions and entry points: `__attribute__`, `main`.

- Important data structures and declarations: top-level objects `unsigned int x[500][500]`, `unsigned int y[500]`, `unsigned int g_sum=0`, `int i, j`, `unsigned int sum`.

- Compiler-facing APIs/features: attributes `noinline`, driver options `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `__attribute__`, `main`. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

- Feature dependencies: attributes `noinline`, tree-parloops dump files and the loop-parallelization runtime.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- The middle-end parloops pipeline is central here, especially legality analysis, reduction recognition, profitability decisions, and dump emission.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

- Loop-parallelization tests can become target- or cost-model-sensitive if profitability heuristics or runtime availability change.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x2.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
