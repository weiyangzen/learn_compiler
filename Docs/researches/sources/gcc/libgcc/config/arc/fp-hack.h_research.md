# Research: sources/gcc/libgcc/config/arc/fp-hack.h

## Purpose
This header performs the single-precision counterpart of `dp-hack.h`, selecting which `fp-bit.c` pieces remain necessary for ARC and optionally renaming generic helpers for debug comparison with assembly routines.

## Important APIs/Data Structures
It controls macros such as `L_addsub_sf`, `L_mul_sf`, `L_div_sf`, `L_si_to_sf`, `L_sf_to_si`, and debug renames like `__addsf3_c`, `__mulsf3_c`, and `__divsf3_c`.

## Control Flow
The logic is purely preprocessor-driven, keyed by `ARC_OPTFPE` and `ARC_FP_DEBUG`. Optimized targets can suppress generic helpers, while debug mode keeps them under renamed symbols for cross-checking.

## Dependencies
It depends on the generic soft-fp build framework and ARC feature macros like `__ARC700__` and `__ARC_FPX_QUARK__`.

## Integration Points
This header pairs with `addsf3.S`, whose debug wrapper can compare assembly results to the C fallback selected here.

## Risks
The same risks as `dp-hack.h` apply: macro drift can alter symbol sets unexpectedly or break debug-comparison builds.

## Test/Build Signals
The main signals are correct symbol selection per hardware/debug mode and result parity between C and assembly single-precision helpers when debug comparison is enabled.
