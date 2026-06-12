# Research: sources/gcc/gcc/testsuite/gcc.dg/autopar/runtime-auto.c

## Purpose

This file is a compile-only regression test for GCC's automatic loop parallelization runtime selection. It validates whether loop-parallelization decisions preserve program semantics and whether the expected optimization dump markers appear.

## Important APIs/Data Structures

- Functions and entry points: `test_parallel_loop`, `main`.

- Important data structures and declarations: top-level objects `int a[N], b[N], c[N]`, `int i`, macros `N`.

- Compiler-facing APIs/features: builtins `__builtin_omp_get_num_threads`, driver options `-O2 -ftree-parallelize-loops -fdump-tree-parloops2-details`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test_parallel_loop`, `main`. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -ftree-parallelize-loops -fdump-tree-parloops2-details`.

- Feature dependencies: builtins `__builtin_omp_get_num_threads`, tree-parloops dump files and the loop-parallelization runtime.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- The middle-end parloops pipeline is central here, especially legality analysis, reduction recognition, profitability decisions, and dump emission.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

- Loop-parallelization tests can become target- or cost-model-sensitive if profitability heuristics or runtime availability change.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -ftree-parallelize-loops -fdump-tree-parloops2-details`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x3.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
