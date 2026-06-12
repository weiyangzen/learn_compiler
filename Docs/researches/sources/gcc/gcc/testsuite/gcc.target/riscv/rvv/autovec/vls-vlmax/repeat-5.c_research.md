# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-5.c

## Purpose
This compile-only test verifies alternating repetition between one scalar argument and one embedded constant `-88`. It checks whether the backend handles mixed dynamic/static byte patterns efficiently.

## Important APIs/Data Structures
The file defines `vnx2qi` through `vnx128qi` and functions `f_vnx2qi` through `f_vnx128qi`. Each function constructs a vector alternating `a` and literal `-88`.

## Control Flow
Every helper builds a literal repeated vector and stores it through `out`. Assembly scans expect seven `vmv.v.x`, six `or`, and one `vslide1down.vx`, with no `slli` count requirement in this variant.

## Dependencies
It depends on `<stdint-gcc.h>`, GCC vector literals, and RV32GCV compilation. The functions are marked `noipa`.

## Integration Points
This file complements `repeat-1.c` by replacing one input scalar with a fixed immediate constant, which can change backend packing choices. `repeat_run-5.c` supplies the runtime validation.

## Risks
The constant `-88` is baked into every pattern, so the test is narrow by design. Assembler-count fragility remains high because several legal packing strategies could exist.

## Test/Build Signals
The compile signal is the expected count of 7 `vmv.v.x`, 6 `or`, and 1 `vslide1down.vx`. The file is not executed.
