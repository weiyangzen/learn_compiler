# Research: sources/gcc/libgcc/config/h8300/sfp-machine.h

## Purpose
Configures generic soft-fp for the H8/300 family, including word size, arithmetic kernels for single/double/quad precision, NaN policy, endianness, and alias support.

## Important APIs/Data Structures
- `_FP_W_TYPE_*` macros choose 32-bit working words.
- `_FP_MUL_MEAT_*` and `_FP_DIV_MEAT_*` select generic soft-fp kernels, including quad precision.
- NaN policy and alias handling are customized through `_FP_CHOOSENAN` and `strong_alias`.

## Control Flow
The header is compile-time policy only: generic soft-fp sources include it and expand its macros into helper implementations.

## Dependencies
Depends on the shared `soft-fp` framework and the target's big-endian layout assumptions.

## Integration Points
This file shapes every H8 floating-point helper built from generic soft-fp code.

## Risks
The comments already flag some choices as not fully checked, so NaN propagation and endian-sensitive packing are the main maintenance risks.

## Test/Build Signals
Build signal is successful S/D/Q soft-fp compilation. Runtime signal is IEEE corner-case testing across NaN, rounding, and endian-sensitive cases.
