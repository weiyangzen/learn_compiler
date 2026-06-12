# Research: sources/gcc/gcc/testsuite/gcc.target/cris/rld-legit2.c

## Purpose
This target-specific regression test exists to a variant of rld-legit1.c only for full code coverage of the initial version of cris_reload_address_legitimized. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `g`.
- Harness options: `-O2`.

## Control Flow
The file builds around `g`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
Key options are `-O2`.
