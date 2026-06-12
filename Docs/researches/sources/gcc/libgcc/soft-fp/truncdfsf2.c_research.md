# Research: sources/gcc/libgcc/soft-fp/truncdfsf2.c

## Purpose
Implements `__truncdfsf2`, a soft-fp conversion helper that narrows `IEEE double` values into `IEEE single` values while preserving IEEE-style rounding and exception behavior through the shared macro layer.

## Important APIs/data structures
Exports `SFtype __truncdfsf2 (DFtype a)` and uses `FP_DECL_D`, `FP_DECL_S`, `FP_UNPACK_SEMIRAW_D`, `FP_TRUNC`, and `FP_PACK_SEMIRAW_S`.

## Control flow
The routine initializes rounding state, unpacks the double input, invokes `FP_TRUNC` with either a one-word or two-word source fraction description, packs the single result, and then handles exceptions. There are no local branches beyond the word-size-dependent macro selection.

## Dependencies
Depends on `soft-fp.h`, `single.h`, and unlisted `double.h`. The file itself is only a wrapper around format front-ends and the shared conversion core.

## Integration points
This is the canonical libgcc software helper for `double -> float` narrowing. Front ends and target expanders can emit a call to it when the conversion is not performed inline or when soft-fp is in use.

## Risks
Because `float` is a strict subset of `double`, most values convert through the generic truncation path, but denormals, signaling NaNs, and exponent overflow still rely on subtle logic in the macro layer. A mistake here would affect a very common conversion path.

## Test/build signals
The file’s minimal structure and explicit exception hook are signals that nearly all behavior is shared across architectures. Portability is expressed through the `_FP_W_TYPE_SIZE < _FP_FRACBITS_D` branch rather than duplicated source files.
