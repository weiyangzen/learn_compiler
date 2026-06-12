# Research: sources/gcc/gcc/m2/pge-boot/Gcbuiltin.cc

## Purpose
This file exposes a small set of math intrinsics under bootstrap-specific names. It acts as a compatibility layer for generated or runtime code that expects `cbuiltin_*` functions.

## Important APIs/Data Structures
The exports include square root, exponential, natural log, trig, arctangent, and floor-based integer conversion for `double`, `float`, and `long double` variants. There are no local data structures or stateful globals.

## Control Flow
Each function is a one-line wrapper around the corresponding libm function, except the `ln` family, which computes natural log as `log(x) / log(exp1)`, and the `entier` family, which floors and casts to `int`. Control flow is therefore direct and non-branchy.

## Dependencies
The file includes `Gcbuiltin.h`, `config.h`, and `system.h`, and relies on host math functions such as `sqrt`, `exp`, `log`, `sin`, `cos`, `tan`, `atan`, and `floor`. The constant `exp1` is hard-coded as an approximation of Euler’s number.

## Integration Points
This module provides an alternative math entry surface alongside `Glibm.cc`. It is likely used where bootstrap-generated code expects GCC builtin-style names rather than the `libm_*` wrapper family.

## Risks
`cbuiltin_lnl` is exported as `arctanl` in the source rather than `cbuiltin_arctanl`, which creates an API inconsistency if the header expects the prefixed name. The `ln` family also needlessly recomputes logarithms of `exp1` instead of using a direct log function, introducing extra floating-point error.

## Test/Build Signals
Tests should confirm symbol names and compare numeric results against the standard libm functions, especially for the `ln` wrappers and the long-double arctangent symbol. Link-time checking against `Gcbuiltin.h` is particularly important because of the naming inconsistency.
