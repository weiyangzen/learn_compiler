# Research: sources/gcc/libgcc/soft-fp/multf3.c

## Purpose
This file exports the libgcc helper `__multf3` for multiplication on IEEE extended precision values. It is a thin ABI wrapper that hands the real work to `soft-fp` macros rather than containing a handwritten algorithm.

## Important APIs/data structures
The key API surface is the exported symbol itself plus `FP_DECL_EX`, `FP_DECL_E`, `FP_MUL_E`, and `FP_PACK_E` or `FP_PACK_RAW_E`. Temporary variables mirror the soft-fp convention of separate unpacked operands (`A`, `B`) and result state (`R`).

## Control flow
Control flow is linear: initialize round mode or exceptions if requested, unpack the incoming values, execute `FP_MUL_E`, repack the result, then flush any accumulated floating-point exception state before returning. The wrapper deliberately keeps all IEEE corner-case handling inside the underlying macros.

## Dependencies
It includes `soft-fp.h` and `quad.h` and therefore depends on the generic `soft-fp` engine plus the IEEE extended precision format description. Compile-time behavior is also affected by local defines such as `no local FP_* policy override`.

## Integration points
GCC emits this helper when the target lacks native support for the corresponding multiplication operation or when the runtime wants a software fallback with libgcc ABI naming. The file integrates with the rest of `soft-fp` only through macros, so any target override of divide or multiply meat code is picked up transparently.

## Risks
Because the implementation is only a wrapper, most correctness risk lives in the macro layer, especially NaN propagation, denormal handling, rounding, and target-supplied multiply or divide meat code. Local regressions would mainly come from using the wrong unpack/pack flavor or omitting exception initialization.

## Test/build signals
Test/build signals are structural rather than explicit: successful compilation proves the format header and generic macro set agree on operand width, and runtime validation comes from whichever libgcc or GCC tests exercise ``__multf3``. There are no local assertions or bespoke self-tests in the file.
