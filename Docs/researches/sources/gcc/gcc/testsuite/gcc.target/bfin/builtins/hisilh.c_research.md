# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/builtins/hisilh.c

## Purpose
This Blackfin builtin regression test isolates __builtin_bfin_mulhisill, __builtin_bfin_mulhisilh, __builtin_bfin_mulhisihl, and 2 more and checks run-time correctness for one narrow fixed-point/DSP scenario.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_bfin_mulhisill, __builtin_bfin_mulhisilh, __builtin_bfin_mulhisihl, __builtin_bfin_mulhisihh, __builtin_bfin_compose_2x16`.
- Defined functions/entry points: `ll, lh, hl, hh, main`.
- Typedefs or packed scalar/vector aliases: `x`.
- Included dependencies: `<stdlib.h>`.
- Harness mode: `run { target bfin*-*-* }` with options `"-O2"`.

## Control Flow
Execution enters `main`, initializes the target-specific values or builtin operands, evaluates the operation under test, and calls `abort()` on any mismatch before returning success. Auxiliary flow stays local to `ll, lh, hl, hh, main`.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path. Local/source dependencies visible in the file are <stdlib.h>. It also depends on frontend recognition and backend lowering for __builtin_bfin_mulhisill, __builtin_bfin_mulhisilh, __builtin_bfin_mulhisihl, __builtin_bfin_mulhisihh, __builtin_bfin_compose_2x16.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions. Runtime checks are narrow and constant-driven, so they may miss nearby corner cases even when this specific path stays green.

## Test/Build Signals
DejaGnu requests `run { target bfin*-*-* }`. Key options are `"-O2"`. At runtime, explicit `abort()` calls mark semantic regressions.
