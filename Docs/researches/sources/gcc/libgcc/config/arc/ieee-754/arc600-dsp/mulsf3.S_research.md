# Research: sources/gcc/libgcc/config/arc/ieee-754/arc600-dsp/mulsf3.S

## Purpose
Supplies the ARC600 DSP variant of `__mulsf3`, libgcc's software single-precision multiply helper. The implementation uses DSP hardware multiply instructions to speed up significand multiplication while preserving IEEE-754 special-case behavior.

## Important APIs/Data Structures
Exports `__mulsf3` and uses constants `.L7f800000` and `.L7fffffff` for exponent masking and sign stripping. It relies on `../arc-ieee-754.h` plus DSP accumulator state (`acc2`) to carry the low part of the product.

## Control Flow
The normal path extracts fractions, inserts hidden bits, multiplies the 24-bit mantissas, then normalizes and rounds the result before merging sign and exponent. Separate labels handle denormal left-normalization for either operand, exceptional inputs via `.Linf_nan_dbl0` and `.Linf_nan_dbl1`, and post-round overflow/underflow transitions through `.Linfinity` and `.Lret_r0`.

## Dependencies
Includes `../arc-ieee-754.h` and assumes ARC600 DSP multiply-accumulate instructions are available. It is an alternative body to the generic `mulsf3.S`, the ARC600 shift-loop version, and the ARC600 mul64 variant.

## Integration Points
Pulled into `lib1funcs.S` when DSP multiply support is selected for ARC600 soft-float libraries. It is the helper used for compiler-emitted single-precision multiplication and any internal libgcc path that lowers to `__mulsf3`.

## Risks
NaN and infinity handling is split across multiple denormal entry points, and some cases depend on preserving exact condition-code state after multiplies. Since the routine packs rounding and overflow handling into a few instructions, accidental instruction substitution can change tie-breaking behavior.

## Test/Build Signals
The debug scaffold compares against `__mulsf3_c`, which implies the assembly is expected to be bit-for-bit compatible with the C implementation except for accepted NaN encodings. Good regression coverage includes zero-sign rules, denormal normalization, `Inf * 0`, NaN payload survival, and halfway rounding cases.
