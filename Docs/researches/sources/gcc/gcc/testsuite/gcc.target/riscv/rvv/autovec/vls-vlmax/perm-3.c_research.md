# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-3.c

## Purpose
This compile-only regression checks the transition point where a constant shuffle index is too large for the immediate gather path and must use register-based gather. It uses the constant lane `55`.

## Important APIs/Data Structures
It includes `perm.h`, defines every `MASK_*` macro as repeated `55`, and generates `permute_TYPE` functions for `vnx64qi`, `vnx128qi`, and `vnx64hi`. The central API under test remains `__builtin_shufflevector`.

## Control Flow
Generated functions compute a constant-index shuffle and write the result through `out`. DejaGNU then scans the output assembly for three `vrgather.vx` instructions, confirming a register operand is used instead of the immediate form.

## Dependencies
The file depends on GCC vector extensions and `perm.h`'s type aliases. It is compiled for RV64GCV with `-mabi=lp64d`.

## Integration Points
This test forms the "large constant index" case in the permutation suite. `perm_run-3.c` provides the semantic check, while this file specifically constrains the code generation strategy.

## Risks
Only three large vectors are covered, so the result should be read as a targeted regression for index selection rather than universal coverage. The exact use of `vrgather.vx` is an implementation expectation that may need updating if the backend gains a different equivalent lowering.

## Test/Build Signals
The file is compile-only and passes when `scan-assembler-times` finds three `vrgather.vx` instructions. No runtime execution occurs here.
