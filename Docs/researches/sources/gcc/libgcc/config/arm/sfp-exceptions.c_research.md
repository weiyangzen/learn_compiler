# Research: sources/gcc/libgcc/config/arm/sfp-exceptions.c

## Purpose
This file provides ARM-specific support for reflecting software floating-point exception bits into the hardware floating-point exception state when `_BitInt` conversions are emulated in software on targets with FP hardware.

## Important APIs/data structures
- Single exported helper: `__sfp_handle_exceptions(int _fex)`.
- Consumes exception flag constants from `sfp-machine.h`: `FP_EX_INVALID`, `FP_EX_DIVZERO`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, `FP_EX_INEXACT`.
- Uses volatile local `float` values (`fp_max`, `fp_min`, `fp_1e32`, `fp_zero`, `fp_one`) as trigger operands.

## Control flow
- The file is compiled only when `__ARM_FP` is true.
- `__sfp_handle_exceptions` checks bits in `_fex` and executes one or more floating operations chosen specifically to raise the corresponding hardware exception flags.
- Invalid or divide-by-zero is triggered via `0.0 / 0.0`.
- Overflow is triggered by adding a large finite value to `FLT_MAX`.
- Underflow is triggered by squaring `FLT_MIN`.
- Inexact is triggered by subtracting `1.0` from `FLT_MAX`.

## Dependencies
- Includes `sfp-machine.h` for exception flag definitions and soft-fp integration hooks.
- Depends on compiler builtins/macros such as `__FLT_MAX__` and `__FLT_MIN__`.
- Exists to support software-emulated `_BitInt` conversion paths elsewhere in soft-fp machinery.

## Integration points
- Invoked indirectly through `FP_HANDLE_EXCEPTIONS` in `sfp-machine.h`.
- Bridges pure software exception bookkeeping (`_fex`) to the architectural FPSCR/FPU status flags expected by surrounding code.
- Relevant only on ARM targets where hardware FP exists but some conversions still run in software.

## Risks
- The trigger operations are intentionally indirect; changes that let the compiler optimize them away would break exception propagation, hence the `volatile` locals.
- Invalid and divide-by-zero share the same trigger sequence, so behavior relies on hardware status semantics rather than per-flag isolation.
- Entire functionality is absent on non-`__ARM_FP` builds.

## Test/build signals
- The file is short and gated by `__ARM_FP`, clearly indicating it is a conditional auxiliary hook rather than a primary soft-float implementation.
- Comment text explicitly ties it to `_BitInt` conversion support, which is the main integration cue.
