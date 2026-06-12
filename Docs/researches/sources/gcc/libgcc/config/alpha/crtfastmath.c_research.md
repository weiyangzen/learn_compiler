# Research: sources/gcc/libgcc/config/alpha/crtfastmath.c

## Purpose
This Alpha startup fragment enables a fast-math floating-point mode that maps denormal inputs and underflowed outputs to zero.

## Important APIs/Data Structures
The relevant API is the constructor `set_fast_math`, which calls `__ieee_set_fp_control` with `IEEE_MAP_DMZ | IEEE_MAP_UMZ`.

## Control Flow
At load time the constructor performs one FP control write and returns.

## Dependencies
It depends on the OSF/1-compatible `__ieee_set_fp_control` interface being available on the target runtime.

## Integration Points
This file parallels the AArch64 fast-math startup fragment but targets Alpha’s FP control model.

## Risks
Like other startup FP-mode changes, it affects the entire process and intentionally trades IEEE denormal behavior for speed.

## Test/Build Signals
A useful signal is observing denormal inputs/underflow outputs being flushed or mapped to zero after startup constructors run.
