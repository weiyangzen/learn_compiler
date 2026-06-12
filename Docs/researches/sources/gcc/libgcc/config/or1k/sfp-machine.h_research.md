# Research: sources/gcc/libgcc/config/or1k/sfp-machine.h

## Purpose
This header configures generic soft-fp templates for the OpenRISC target.

## Important APIs/Data Structures
It defines soft-fp base types, multiply/divide meat macros, NaN defaults, `_FP_CHOOSENAN`, rounding-mode and exception bit encodings, `_FP_DECL_EX`, `FP_ROUNDMODE`, optional `FP_INIT_ROUNDMODE` and `FP_HANDLE_EXCEPTIONS` for `__or1k_hard_float__`, big-endian byte order, `_FP_TININESS_AFTER_ROUNDING`, and the `strong_alias` helper.

## Control Flow
There is no direct runtime function here. Instead, generic soft-fp operations expand these macros to determine arithmetic internals, NaN propagation, rounding-mode reads from SPR 20, and exception writes back to the floating-point control/status register.

## Dependencies
The header depends on the generic soft-fp framework and, for hard-float-assisted rounding/exception state, OpenRISC assembly access to SPR 20.

## Integration Points
Every OR1K soft-fp routine compiled from shared templates includes this header so the templates pick the correct word size, endianness, and rounding/exception plumbing for the target.

## Risks
As with any `sfp-machine.h`, a small macro bug produces broad, systematic misbehavior. The file includes a "Someone please check this" note on NaN choice logic, which marks NaN handling as an explicit audit target. The hard-float path also assumes SPR semantics compatible with the runtime.

## Test/Build Signals
Signals include soft-fp template builds succeeding, correct behavior under big-endian assumptions, and runtime validation for rounding modes, raised exception bits, and NaN propagation across single/double/quad operations.
