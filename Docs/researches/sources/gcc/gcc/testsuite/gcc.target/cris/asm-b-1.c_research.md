# Research: sources/gcc/gcc/testsuite/gcc.target/cris/asm-b-1.c

## Purpose
This target-specific regression test exists to checking that the "b" constraint is accepted, for all target variants. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `sys_ipc`.
- Harness mode: `assemble` with options `"-O2"`.

## Control Flow
The file builds around `sys_ipc`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-O2"`.
