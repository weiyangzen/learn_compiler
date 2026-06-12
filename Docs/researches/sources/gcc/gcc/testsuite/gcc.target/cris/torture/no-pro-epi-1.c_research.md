# Research: sources/gcc/gcc/testsuite/gcc.target/cris/torture/no-pro-epi-1.c

## Purpose
This target-specific regression test provides a compact translation unit that exercises one backend behavior with minimal source noise, making code-generation changes easy to detect.

## Important APIs/Data Structures
- Defined functions/entry points: `f`.
- Harness options: `-mno-prologue-epilogue`.

## Control Flow
The file builds around `f`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
Key options are `-mno-prologue-epilogue`.
