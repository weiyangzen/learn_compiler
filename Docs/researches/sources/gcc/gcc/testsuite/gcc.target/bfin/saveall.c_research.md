# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/saveall.c

## Purpose
This target-specific runtime regression test executes a small program, compares target-sensitive results against constants, and aborts if code generation or builtin semantics regress.

## Important APIs/Data Structures
- Defined functions/entry points: `foo, main`.
- Harness mode: `run { target bfin*-*-* }` with options `"-fomit-frame-pointer"`.

## Control Flow
The file builds around `foo, main`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions.

## Test/Build Signals
DejaGnu requests `run { target bfin*-*-* }`. Key options are `"-fomit-frame-pointer"`.
