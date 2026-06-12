# Research: sources/gcc/libgcc/soft-fp/single.h

## Purpose
Defines the single-precision front-end for soft-fp, including the `SFtype` alias, IEEE single constants, raw layout, and the `FP_*_S` macro family used by the single-precision wrappers in this subset.

## Important APIs/data structures
Important definitions include `SFtype`, `union _FP_UNION_S`, `_FP_FRACBITS_S`, `_FP_EXPBITS_S`, `_FP_EXPBIAS_S`, `_FP_IMPLBIT_S`, `FP_DECL_S`, `FP_UNPACK_RAW_S`, `FP_UNPACK_SEMIRAW_S`, `FP_PACK_RAW_S`, `FP_PACK_SEMIRAW_S`, `FP_NEG_S`, `FP_SUB_S`, `FP_CMP_UNORD_S`, and `FP_FMA_S`.

## Control flow
The header mostly wraps generic operations with the single-precision format code and one-word backend count. Unpack macros optionally canonicalize or semi-canonicalize values after raw extraction; pack macros optionally inhibit writes when the target policy requests it. A small amount of host-width branching chooses whether single-precision FMA uses one or two words of double-width intermediate state.

## Dependencies
Depends on `soft-fp.h` for the base macro layer, configuration hooks, and word helpers. It assumes `_FP_W_TYPE_SIZE >= 32` and requires target-provided byte-order and struct-layout policy to make the raw union field mapping correct.

## Integration points
Directly used by `negsf2.c`, `subsf3.c`, `unordsf2.c`, `truncsfbf2.c`, and `truncsfhf2.c`, and indirectly used as the intermediate format in `truncbfhf2.c` and `trunchfbf2.c`. It is the main bridge between native `float` values and the shared soft-fp core in this subset.

## Risks
The raw union and bit-field layout are target-sensitive, and the header’s contracts assume single precision fits inside one soft-fp word. Changes to `_FP_IMPLBIT_S`, the quiet-NaN bit definitions, or the FMA width branch can affect many routines at once.

## Test/build signals
The explicit compile-time error for `_FP_W_TYPE_SIZE < 32` is the key build signal. The header’s very small amount of format-specific logic relative to the large macro surface is also a signal that most correctness testing has to happen through the shared arithmetic and conversion entry points rather than inside this file.
