# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/mcpu-default.c

## Purpose
This file is a processor-selection smoke test that ensures the named `-mcpu` variant is recognized and that GCC can compile a minimal translation unit with that backend configuration.

## Important APIs/Data Structures
- Harness mode: `preprocess` with options `none`.

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions.

## Test/Build Signals
DejaGnu requests `preprocess`.
