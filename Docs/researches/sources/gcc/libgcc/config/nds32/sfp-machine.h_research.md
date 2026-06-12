# Research: sources/gcc/libgcc/config/nds32/sfp-machine.h

## Purpose
This header configures the generic soft-fp implementation for the Andes NDS32 target.

## Important APIs/Data Structures
It defines the soft-fp word types (`_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`), comparison result type `CMPtype`, multiply/divide meat macros for single, double, and quad precision, NaN selection policy macros, byte-order constants, and a `strong_alias` helper. When `NDS32_ABI_2FP_PLUS` is enabled it also defines rounding-mode constants, `_FP_DECL_EX`, `FP_INIT_ROUNDMODE`, and `FP_ROUNDMODE` via `__builtin_nds32_fmfcsr`.

## Control Flow
This is macro configuration rather than executable control flow. Generic soft-fp code includes this header and expands the target-specific multiply, divide, NaN propagation, endianness, and rounding-mode hooks into its own arithmetic routines.

## Dependencies
The header assumes the presence of the generic soft-fp framework macros such as `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`, `_FP_QNANBIT_*`, and `umul_ppmm`. Optional rounding support depends on the NDS32 FCSR builtin.

## Integration Points
All NDS32 libgcc or libc software floating-point operations that include the shared soft-fp templates rely on this header to bind those templates to target word size, endian model, and hardware rounding-mode access.

## Risks
Incorrect macro choices here produce systematic floating-point misbehavior across the entire soft-fp stack. The comment on `_FP_CHOOSENAN` explicitly signals uncertainty, so NaN selection semantics are a review hotspot. Endianness and ABI-specific rounding extraction are also fragile integration points.

## Test/Build Signals
Signals include successful expansion of soft-fp templates, correct alias generation, and conformance tests for rounding modes, NaN propagation, tininess handling, and mixed-endian builds. Breakage would usually affect many soft-fp routines at once rather than one isolated symbol.
