# Research: sources/gcc/gcc/m2/mc-boot-ch/Gcbuiltin.c

## Purpose
Provides callable wrappers for selected math intrinsics and fallback builtins used by the Modula-2 runtime.

## Important APIs/Data Structures
Exports wrappers for `sqrt`, `exp`, `ln`, `sin`, `cos`, `tan`, `arctan`, and `entier` across `double`, `float`, and `long double` variants where applicable. The only local constant is `exp1`, used to derive natural logarithms from base-`e` identities.

## Control Flow
Most functions are one-line forwards to `libm`. The `cbuiltin_ln*` family computes `log(x) / log(exp1)` rather than calling a dedicated `log`-is-ln identity directly. `cbuiltin_entier*` floors the value and truncates to `int`.

## Dependencies
Depends on `Gcbuiltin.h`, `config.h`, `system.h`, and underlying math-library functions such as `sqrt`, `exp`, `log`, `sin`, `cos`, `tan`, `atan`, and `floor`.

## Integration Points
This file is part of the fallback runtime surface for math operations when the compiler cannot or does not inline builtins. It complements declaration modules like `libm.def` and wrapper modules such as `wrapc.def`.

## Risks
The long-double arctangent wrapper is named `arctanl` rather than `cbuiltin_arctanl`, which stands out against the rest of the naming scheme and may be accidental. Computing natural log via `log(x)/log(exp1)` introduces unnecessary extra error versus returning `log(x)` directly. `cbuiltin_entier*` also risks narrowing overflow when large values are cast to `int`.

## Test/Build Signals
Build signal is successful linkage against the math library and any header declarations in `Gcbuiltin.h`. Runtime validation should compare wrapper outputs against known `libm` results across all supported precisions, including edge cases for negative values, infinities, NaNs, and large floors.
