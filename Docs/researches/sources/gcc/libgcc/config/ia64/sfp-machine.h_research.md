# Research: sources/gcc/libgcc/config/ia64/sfp-machine.h

## Purpose
Configures the generic soft-fp framework for IA-64 by defining word sizes, comparison types, NaN selection policy, exception masks, rounding controls, endian assumptions, and the exception handoff hook.

## Important APIs/Data Structures
Important items include `_FP_W_TYPE_SIZE`, `_FP_MUL_MEAT_Q`, `_FP_DIV_MEAT_Q`, the `CMPtype` typedef, `_FP_CHOOSENAN`, the `FP_EX_*` bit masks, `FP_HANDLE_EXCEPTIONS`, `FP_INIT_ROUNDMODE`, and `FP_ROUNDMODE`.

## Control Flow
There is almost no runtime flow in the header itself. Instead it parameterizes generic soft-fp templates so those templates emit IA-64-specific multiply/divide mechanics, NaN propagation, rounding-mode reads from `ar.fpsr`, and post-operation exception handling via `__sfp_handle_exceptions`.

## Dependencies
Depends on the generic soft-fp template headers that consume these macros and on IA-64 inline assembly for FPSR access.

## Integration Points
This header is a core integration surface between generic software FP algorithms and the IA-64 architecture model used by libgcc.

## Risks
Macro-level misconfiguration here would affect every soft-fp operation compiled for IA-64, including NaN behavior, exception delivery, and rounding semantics.

## Test/Build Signals
Build signals include successful compilation of soft-fp sources that include this header. Runtime signals are consistent rounding, NaN selection, and exception behavior across the software-emulated helper set.
