# Research: sources/gcc/gcc/testsuite/gcc.target/cris/sync-1.c

## Purpose
This target-specific regression test exists to check that we can assemble both base atomic variants, for v0. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__atomic_fetch_nand, __atomic_fetch_add, __atomic_exchange`.
- Defined functions/entry points: `sfa, acen`.
- Local macros used to shape the test: `type, op, xchg`.
- Harness mode: `assemble` with options `"-O2 -march=v0" { target { ! march_option } }`.

## Control Flow
The file builds around `sfa, acen`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. It also depends on frontend recognition and backend lowering for __atomic_fetch_nand, __atomic_fetch_add, __atomic_exchange.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-O2 -march=v0" { target { ! march_option } }`.
