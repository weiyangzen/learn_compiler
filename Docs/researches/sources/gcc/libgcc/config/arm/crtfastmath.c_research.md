# Research: sources/gcc/libgcc/config/arm/crtfastmath.c

## Purpose
Implements a constructor that enables flush-to-zero mode in the VFP FPSCR when code is built with fast-math support on ARM hard-float targets.

## Important APIs/Data Structures
Defines `FPSCR_FZ` and the constructor function `__arm_set_fast_math`. The only relevant state is the saved and modified FPSCR value.

## Control Flow
At startup, the constructor reads FPSCR with `vmrs`, sets the flush-to-zero bit, and writes the result back with `vmsr`. The entire file is excluded when `__SOFTFP__` is defined.

## Dependencies
Depends on VFP register access instructions and constructor support from the toolchain/runtime. It is gated by `__SOFTFP__` and therefore only applies to hard-float/VFP-enabled builds.

## Integration Points
This file is linked into startup objects for ARM fast-math configurations so the runtime FP environment matches compiler assumptions. It affects all floating-point code executed after constructors run.

## Risks
Changing global FPSCR state at startup is process-wide behavior and can surprise code that expects strict IEEE handling of subnormals. The constructor ordering also matters if other startup code touches FPSCR.

## Test/Build Signals
Presence only on non-softfp builds is the key build signal. Runtime verification should inspect FPSCR after startup and confirm denormal inputs are flushed to zero under fast-math configurations.
