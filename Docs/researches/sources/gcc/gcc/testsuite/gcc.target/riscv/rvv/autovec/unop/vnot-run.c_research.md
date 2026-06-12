# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vnot-run.c

## Purpose
Runs the bitwise-not kernels from `vnot-template.h` and checks exact integer complement results over representative signed and unsigned ranges.

## Important APIs/Data Structures
The file uses `RUN`, `RUN2`, and `RUN_ALL` macros together with `assert`. Important implementation surface is just the template-generated unary loops.

## Control Flow
Each covered type allocates a local array of size `255`, initializes it from either `i - 127` or `i`, runs `vnot_<TYPE>` in-place, and validates every lane against the scalar complement.

## Dependencies
Headers/includes: `vnot-template.h`, `assert.h`. Key test options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl`.

## Integration Points
The run file is a direct consumer of the shared template and the DejaGnu run harness. It does not use extra helper headers beyond `assert.h` because the expected result is exact and purely scalar.

## Risks
The file mixes signed and unsigned verification, so any target-dependent integer promotion bug can surface here. It remains a loop-level test rather than a dedicated mask-register test, so failures need backend interpretation.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl`. Scan/build signals: No explicit dg-final scan appears in the file.
