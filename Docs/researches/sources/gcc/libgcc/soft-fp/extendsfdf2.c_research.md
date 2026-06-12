# Research: sources/gcc/libgcc/soft-fp/extendsfdf2.c

## Purpose
This file exports `__extendsfdf2` to widen a IEEE single precision value into IEEE double precision. It is another wrapper around the shared `FP_EXTEND` machinery, with no local numeric algorithm beyond choosing the right limb counts.

## Important APIs/data structures
The important interfaces are `FP_DECL_EX`, `FP_DECL_S`, `FP_DECL_D`, `FP_EXTEND`, `FP_UNPACK_RAW_S`, and `FP_PACK_RAW_D`. Several files also define `FP_NO_EXACT_UNDERFLOW`, which changes how underflow reporting is handled during widening.

## Control flow
Control flow is: initialize exception state, raw-unpack the source operand, choose the `FP_EXTEND` limb geometry based on `_FP_W_TYPE_SIZE`, pack the widened destination value, then report any pending exceptions. The `_FP_W_TYPE_SIZE < 64` branch is purely about how many machine words the internal fraction occupies, not about a different user-visible algorithm.

## Dependencies
It includes `soft-fp.h`, `single.h`, and `double.h` and relies on both source and destination format headers supplying compatible raw pack/unpack definitions. Relevant compile-time branches in the file include `_FP_W_TYPE_SIZE < _FP_FRACBITS_D`.

## Integration points
GCC uses these helpers for language-level widening conversions when the target ABI needs a runtime routine, such as half-to-double or extended-to-quad promotion. The file integrates with the common soft-fp rounding and exception model instead of open-coding format-specific bit moves.

## Risks
Correctness hinges on selecting the right source/destination limb counts and raw-versus-canonical pack paths, especially for NaNs, signed zeros, and subnormals. Because several variants suppress exact-underflow signaling, regression risk also includes accidentally changing the exception contract while preserving the numeric value.

## Test/build signals
Build signals come from the explicit `_FP_W_TYPE_SIZE` branch and from successful inclusion of both format headers. There are no standalone tests here; confidence comes from conversion tests that call the exported symbol and from target builds covering both 32-bit and 64-bit internal word sizes.
