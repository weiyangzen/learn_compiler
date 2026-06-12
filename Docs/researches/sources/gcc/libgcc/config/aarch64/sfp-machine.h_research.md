# Research: sources/gcc/libgcc/config/aarch64/sfp-machine.h

## Purpose
This header specializes GCC’s generic soft-fp implementation for AArch64, defining word sizes, NaN policy, multiplication/division helpers, exception behavior, rounding-mode access, endianness, and strong-alias helpers.

## Important APIs/Data Structures
Important definitions include `_FP_W_TYPE`, `_FP_MUL_MEAT_Q`, `_FP_DIV_MEAT_Q`, `_FP_CHOOSENAN`, the `FP_EX_*` mask set, `FP_HANDLE_EXCEPTIONS`, `FP_TRAPPING_EXCEPTIONS`, `FP_INIT_ROUNDMODE`, `FP_ROUNDMODE`, and `strong_alias`. It also defines the target comparison result type `CMPtype`.

## Control Flow
The file is macro-only, but it guides runtime flow in soft-fp code by deciding how exceptions are handled and how rounding mode is fetched from `fpcr` through inline assembly.

## Dependencies
It depends on the surrounding soft-fp framework expecting these macros and on `__sfp_handle_exceptions` being available when exception handling is enabled.

## Integration Points
`sfp-exceptions.c` implements the hook declared here, and `libgcc/Makefile.in` links `sfp-machine.h` into the build tree using the target-selected `$(sfp_machine_header)` path.

## Risks
This file is central to soft-fp correctness. Incorrect NaN-selection, rounding-mode, or exception macros would affect many generated libgcc arithmetic helpers beyond the files listed here.

## Test/Build Signals
Build signals are successful symlink creation through `Makefile.in` and soft-fp compilation including this header. Runtime signals include correct NaN propagation, correct rounding-mode observation from FPCR, and exception handling invoking `__sfp_handle_exceptions` when `_fex` is nonzero.
