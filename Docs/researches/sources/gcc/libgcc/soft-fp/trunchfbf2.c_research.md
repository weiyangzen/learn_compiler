# Research: sources/gcc/libgcc/soft-fp/trunchfbf2.c

## Purpose
Implements `__trunchfbf2`, a soft-fp conversion helper that narrows `IEEE half` values into `bfloat16` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `BFtype __trunchfbf2 (HFtype a)`. It allocates `FP_DECL_H (A)`, `FP_DECL_S (B)`, and `FP_DECL_B (R)`, uses `FP_UNPACK_RAW_H`, `FP_EXTEND (S, H, 1, 1, B, A)`, `FP_PACK_RAW_S`, `FP_UNPACK_SEMIRAW_S`, `FP_TRUNC (B, S, 1, 1, R, B)`, and `FP_PACK_SEMIRAW_B`.

## Control flow
The function initializes rounding state, unpacks the half input in raw form, extends it losslessly to single precision, repacks that intermediate as an actual `SFtype`, unpacks it again in semi-raw form, narrows it to bfloat16, then packs and returns the result. There is no special-case fast path here because the lossless half-to-single extension is already straightforward.

## Dependencies
Depends on `soft-fp.h`, `brain.h`, `half.h`, and `single.h`. As with the reverse conversion, the file only knows these formats through their published macros and uses single precision as the common bridge.

## Integration points
This helper is the libgcc bridge between two 16-bit formats that are not subsets of one another. By routing through single precision it reuses the generic extend/truncate semantics rather than duplicating separate half-to-bfloat conversion rules.

## Risks
Two-stage conversion means payload handling and signaling-NaN behavior are distributed across both the extend and truncate phases. If either stage changes its NaN or denormal contract, this wrapper could lose information or raise exceptions at the wrong point.

## Test/build signals
The comment explaining that the formats are unordered is an important maintenance signal: this is not meant to be a simple bit reinterpretation. The presence of `FP_HANDLE_EXCEPTIONS` confirms that callers expect IEEE-style status propagation.
