# Research: sources/gcc/libgcc/config/rs6000/_mulkc3.c

## Purpose
Implements complex IEEE-128 multiplication for PowerPC, including recovery logic for NaN results caused by infinities or overflow.

## Important APIs/data structures
- Exports `__mulkc3` or `__mulkc3_sw` depending on hardware-dispatch configuration.
- Uses `TFtype`/`TCtype` from `quad-float128.h`.
- Uses `COPYSIGN`, `INFINITY`, `isnan`, and `isinf` builtins/macros.

## Control flow
- Computes the four real products `ac`, `bd`, `ad`, and `bc`, then forms `x = ac - bd` and `y = ad + bc`.
- If both components are NaN, it checks for infinite operands or overflowed partial products, boxes infinities and zeroes NaNs as needed, then recomputes the final expression scaled by infinity.

## Dependencies
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Serves as the software or fallback implementation for PowerPC float128 complex multiply and is selected by `float128-ifunc.c`.

## Risks
- Recovery of NaN+iNaN cases is subtle and tied to IEEE complex arithmetic expectations.
- The exact ABI type depends on whether the compiler represents quad as `_Float128` or `long double`.

## Test/build signals
- Tests should hit infinite operands, NaN contamination, overflow in intermediate products, and ordinary complex multiply identities.

