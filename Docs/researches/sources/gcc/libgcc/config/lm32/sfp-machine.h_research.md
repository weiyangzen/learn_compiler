# Research: sources/gcc/libgcc/config/lm32/sfp-machine.h

## Purpose
This header configures GCC's soft-fp framework for LM32 by defining limb sizes, multiplication/division strategies, NaN policy, endianness, and alias helpers.

## Important APIs/Data Structures
- Core configuration macros include `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WS_TYPE`, and `_FP_I_TYPE`.
- Operation-selection macros such as `_FP_MUL_MEAT_S/D/Q` and `_FP_DIV_MEAT_S/D/Q` choose the underlying generic soft-fp algorithms.
- NaN behavior is set through `_FP_NANFRAC_*`, `_FP_NANSIGN_*`, `_FP_KEEPNANFRACP`, `_FP_QNANNEGATEDP`, and `_FP_CHOOSENAN`.
- The header also fixes `__BYTE_ORDER` to `__BIG_ENDIAN` and defines `strong_alias`.

## Control Flow
- There is no runtime logic in the header itself; instead it steers how generic soft-fp templates instantiate arithmetic and comparison routines for LM32.
- The chosen multiply/divide macros map single, double, and quad operations onto one-, two-, or four-word helper kernels.
- NaN-selection macros preserve payloads in a target-specific way when the generic soft-fp code asks which operand should dominate.

## Dependencies
- The header depends on GCC's generic soft-fp infrastructure and helper macros such as `umul_ppmm`, `_FP_MUL_MEAT_*`, and `_FP_DIV_MEAT_*`.
- It also depends on the target actually being big-endian as declared here.

## Integration Points
- Every LM32 soft-float libgcc routine generated from the shared soft-fp templates uses this header as its machine-description layer.
- The alias macro supports the symbol-export patterns expected by libgcc and the compiler.

## Risks
- The in-file comment `Someone please check this` on `_FP_CHOOSENAN` is a direct maintenance warning that NaN-selection behavior may be under-validated.
- Endianness is hard-coded, so any bi-endian or little-endian LM32 configuration would need a different header or risk silently wrong bit layouts.

## Test/Build Signals
- The signal is mostly indirect: successful generation and execution of LM32 soft-fp routines for `float`, `double`, and `long double` operations.
- NaN, denormal, and divide tests are especially important because this header chooses the generic kernels and exception/tininess policy.
