# Research: sources/gcc/gcc/testsuite/gcc.dg/autopar/reduc-4.c

## Purpose

This file is a compile-only regression test for GCC's automatic loop parallelization reduction. It validates whether loop-parallelization decisions preserve program semantics and whether the expected optimization dump markers appear.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: driver options `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized --param parloops-chunk-size=100`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: `"reduc-3.c"`.

- Compiler flags/directives: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized --param parloops-chunk-size=100`.

- Feature dependencies: tree-parloops dump files and the loop-parallelization runtime.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- The middle-end parloops pipeline is central here, especially legality analysis, reduction recognition, profitability decisions, and dump emission.

## Risks

- Loop-parallelization tests can become target- or cost-model-sensitive if profitability heuristics or runtime availability change.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -ftree-parallelize-loops=4 -fdump-tree-parloops2-details -fdump-tree-optimized --param parloops-chunk-size=100`.

- Directive mix: `dg-do` x1, `dg-options` x1.
