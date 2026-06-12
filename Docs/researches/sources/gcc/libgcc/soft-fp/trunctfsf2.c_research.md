# Research: sources/gcc/libgcc/soft-fp/trunctfsf2.c

## Purpose
Implements `__trunctfsf2`, a soft-fp conversion helper that narrows `IEEE quad` values into `IEEE single` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `SFtype __trunctfsf2 (TFtype a)`. The main macros are `FP_DECL_Q`, `FP_DECL_S`, `FP_UNPACK_SEMIRAW_Q`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_S`.

## Control flow
After rounding-mode initialization, the function unpacks the quad source, narrows it with `(1, 4)` or `(1, 2)` source-word parameters depending on `_FP_W_TYPE_SIZE`, packs the single result, and emits exceptions.

## Dependencies
Depends on `soft-fp.h`, `single.h`, and `quad.h`. The file supplies only the correct front-end choice and source-width parameters to the shared soft-fp conversion logic.

## Integration points
This is the libgcc fallback for quad-to-single conversion. It is one of the places where the generic truncation core is exercised with the largest gap between source width and destination width among IEEE base formats in the subset.

## Risks
Discarding so many low bits makes correct sticky-bit formation essential. A bad source-word parameter would not just change performance; it would break the rounding boundary and therefore the returned numerical result.

## Test/build signals
The file has the standard soft-fp shape and no bespoke tests. The build signal to watch is the host-word conditional, which determines whether quad is modeled as four words or two.
