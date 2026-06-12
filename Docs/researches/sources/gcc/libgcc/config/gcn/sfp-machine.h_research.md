# Research: sources/gcc/libgcc/config/gcn/sfp-machine.h

## Purpose
Configures generic soft-fp for the GCN target by choosing word size, arithmetic kernels, NaN-selection policy, endianness, and alias support.

## Important APIs/Data Structures
- `_FP_W_TYPE_*` macros define 32-bit soft-fp working words.
- `_FP_MUL_MEAT_*` and `_FP_DIV_MEAT_*` choose the generic kernel families.
- `_FP_CHOOSENAN` and `strong_alias` customize NaN behavior and symbol aliasing.

## Control Flow
This header has compile-time rather than runtime control flow: generic soft-fp sources include it and expand its macros while building helper bodies.

## Dependencies
Depends on the shared `soft-fp` macro vocabulary and amdgcn byte-order assumptions.

## Integration Points
It is a target policy layer consumed by GCN floating-point helper builds rather than a direct exported module.

## Risks
NaN propagation policy and the 32-bit-word workaround for `TImode` limitations are the main maintenance risks.

## Test/Build Signals
Build signal is successful soft-fp compilation; runtime signal is IEEE corner-case coverage for NaNs, zeros, and rounding.
