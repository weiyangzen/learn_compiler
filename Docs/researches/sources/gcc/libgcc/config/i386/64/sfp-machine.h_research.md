# Research: sources/gcc/libgcc/config/i386/64/sfp-machine.h

## Purpose
Specializes generic soft-fp for x86-64 using 64-bit working words, TF/Q-mode support, MXCSR-based rounding state, and the helper macros needed by generic soft-fp code.

## Important APIs/Data Structures
- `_FP_W_TYPE_*` macros choose 64-bit limbs.
- `TItype`/`UTItype` and `TI_BITS` describe wide integer support used by the helper logic.
- Hard-float rounding support snapshots MXCSR for later soft-fp exception and rounding decisions.

## Control Flow
Generic soft-fp sources include this header and expand its arithmetic/rounding macros into concrete helper bodies. On hard-float builds the header captures MXCSR so later logic can inspect the active rounding mode and trap masks.

## Dependencies
Depends on x86-64 MXCSR semantics, GCC mode support, and the shared soft-fp macro vocabulary.

## Integration Points
This file is the target policy layer for x86-64 soft-fp helper implementations, especially TF/Q-mode operations and compares.

## Risks
Quad-precision representation, NaN payload layout, and exception-bit conventions are ABI-sensitive and easy to break silently.

## Test/Build Signals
Build signal is successful soft-fp helper compilation on x86-64. Runtime signal is TF/Q-mode arithmetic and compare coverage with rounding-sensitive cases.
