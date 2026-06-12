# Research: sources/gcc/libgcc/soft-fp/subsf3.c

## Purpose
Provides the software floating-point subtraction helper `__subsf3` for `single-precision` operands. The wrapper hands native `SFtype` values to the generic soft-fp arithmetic machinery and returns the rounded result.

## Important APIs/data structures
Exports `__subsf3(SFtype a, SFtype b)`. It uses `FP_DECL_EX` for the per-call exception accumulator, `FP_DECL_S` for operand/result temporaries, `FP_UNPACK_SEMIRAW_S` to enter semi-raw form, `FP_SUB_S` for the arithmetic, and `FP_PACK_SEMIRAW_S` to repack the rounded result.

## Control flow
The function initializes the current rounding mode, unpacks both inputs in semi-raw form, performs subtraction, packs the semi-raw result, and finally hands pending exceptions to the target hook. There is no local branching; all IEEE case analysis is inside the shared macros.

## Dependencies
Depends on `soft-fp.h` for exception/rounding hooks and on `single.h` for the format-specific packing, unpacking, and arithmetic front-ends. The actual arithmetic semantics come from `_FP_SUB` in `op-common.h` and the word helpers included by `soft-fp.h`.

## Integration points
`__subsf3` is a standard libgcc helper that compiler-generated code can call when hardware `single-precision` subtraction is unavailable or redirected to software emulation.

## Risks
Subtraction inherits all of the tricky paths from the soft-fp core: NaN propagation, denormal handling, cancellation, underflow, and rounding-mode-dependent overflow. This wrapper does not defend against mistakes there; it only sequences the shared primitives.

## Test/build signals
The presence of `FP_INIT_ROUNDMODE` and `FP_HANDLE_EXCEPTIONS` shows that this helper expects target-specific rounding and trap policy to matter. No file-local assertions or tests appear here, so regression confidence comes from the broader soft-fp build/test set.
