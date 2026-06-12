# Research: sources/gcc/libgcc/soft-fp/negtf2.c

## Purpose
Implements the libgcc soft-fp entry point `__negtf2` for unary negation of quad-precision values. The file is intentionally thin: it converts a native `TFtype` into the internal soft-fp representation, flips the sign through the shared macro layer, and repacks the result.

## Important APIs/data structures
The only exported API is `__negtf2(TFtype a)`. Internally it uses `FP_DECL_Q` for operand/result temporaries, `FP_UNPACK_RAW_Q` to split the incoming floating value into sign/exponent/fraction fields, `FP_NEG_Q` to build the negated value, and `FP_PACK_RAW_Q` to reconstruct the machine-format return value.

## Control flow
The routine is straight-line code with no local branching. It allocates two soft-fp temporaries, unpacks the input in raw form, applies negation, packs the raw result, and returns it.

## Dependencies
Depends on `soft-fp.h` for the shared exception/configuration layer and on `quad.h` for the format-specific type aliases, unions, and operation macros.

## Integration points
This symbol is the libgcc fallback used when the compiler needs a software implementation of `quad-precision` negation. Its real semantics come from `_FP_NEG` in the shared soft-fp headers, so any change in the macro layer affects this entry point.

## Risks
Because the file uses raw unpack/pack, it relies on the shared macro layer to preserve IEEE bit-level behavior for zeros, infinities, and NaNs. Any target-specific struct layout or endianness mismatch in the soft-fp headers would surface here immediately.

## Test/build signals
The absence of `FP_INIT_ROUNDMODE` and `FP_HANDLE_EXCEPTIONS` is a useful signal: the operation is expected to be a pure sign transformation with no rounding path. Build integration is through the normal libgcc soft-fp object list rather than file-local tests.
