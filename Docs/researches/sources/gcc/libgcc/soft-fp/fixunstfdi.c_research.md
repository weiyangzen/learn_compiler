# Research: sources/gcc/libgcc/soft-fp/fixunstfdi.c

## Purpose
This file implements `__fixunstfdi` to convert a IEEE extended precision operand into a fixed-width unsigned integer result. It delegates the actual IEEE conversion semantics to the `FP_TO_INT_E` macro family.

## Important APIs/data structures
Important items are the exported conversion symbol, `FP_DECL_EX`, `FP_DECL_E`, `FP_UNPACK_RAW_E`, `FP_TO_INT_E`, and the destination-width constants `DI_BITS`. The return object is a plain scalar integer type such as `SItype`, `DItype`, `USItype`, or `UTItype`.

## Control flow
The function initializes exception tracking, raw-unpacks the floating operand, converts it through `FP_TO_INT_E` using the requested width/sign policy, handles any invalid or inexact status, and returns the scalar result. There is no local branching beyond whatever the macro expands to for special cases like NaNs, infinities, or out-of-range exponents.

## Dependencies
It depends on `soft-fp.h` and `quad.h` and on the machine mode typedefs defined by the surrounding libgcc build. The use of raw unpacking keeps the conversion macro responsible for sign, exponent, and exceptional classification.

## Integration points
GCC lowers casts from floating-point to integer into helpers like this on targets that need software emulation or standardized runtime entry points. These files therefore bridge frontend conversion semantics to the common `soft-fp` core.

## Risks
The primary risks are off-by-one width selection, mismatched signedness in the final macro argument, and subtle exception behavior for negative-to-unsigned conversions. Because the file is minimal, even a one-token change can alter the ABI-visible result for overflow or NaN inputs.

## Test/build signals
Useful build signals are the explicit width macros `DI_BITS` and the clean compilation of the format header plus target integer typedefs. No file-local tests exist; the helper is expected to be covered by libgcc conversion tests and compiler-generated casts.
