# Research: sources/gcc/gcc/testsuite/gcc.target/bfin/builtins/dspaddsubsat_fr2x16-1.c

## Purpose
This Blackfin builtin regression test isolates __builtin_bfin_compose_2x16, __builtin_bfin_dspaddsubsat, __builtin_bfin_extract_hi, and 1 more and checks run-time correctness for one narrow fixed-point/DSP scenario.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_bfin_compose_2x16, __builtin_bfin_dspaddsubsat, __builtin_bfin_extract_hi, __builtin_bfin_extract_lo`.
- Defined functions/entry points: `main`.
- Typedefs or packed scalar/vector aliases: `fract2x16, fract16`.

## Control Flow
Execution enters `main`, initializes the target-specific values or builtin operands, evaluates the operation under test, and calls `abort()` on any mismatch before returning success. Auxiliary flow stays local to `main`.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bfin` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_bfin_compose_2x16, __builtin_bfin_dspaddsubsat, __builtin_bfin_extract_hi, __builtin_bfin_extract_lo.

## Integration Points
The case integrates with the Blackfin backend, especially builtin expanders, machine descriptions, and assembler pattern checks.

## Risks
Blackfin fixed-point saturation, lane ordering, and exact builtin lowering can vary across optimization levels or ABI assumptions. Runtime checks are narrow and constant-driven, so they may miss nearby corner cases even when this specific path stays green.

## Test/Build Signals
At runtime, explicit `abort()` calls mark semantic regressions.
