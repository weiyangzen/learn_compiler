# Research: sources/gcc/libgcc/config/c6x/unwind-c6x.c

## Purpose
This file implements the C6X language-independent unwinder runtime. It defines the virtual register set accessors used by libgcc unwinding, hooks the target into the shared ARM-like unwind core, and exports the ABI personality entry points.

## Important APIs/Data Structures
Key structs/types: struct core_regs, typedef struct, struct core_regs core;. Notable macros/constants: NUM_SAVED_REGS, R_B0, R_B3, R_B15, R_SP, R_LR, R_PC, VRS_PC(vrs), VRS_SP(vrs), VRS_RETURN(vrs).

## Control Flow
The file defines VRS get/set primitives first, then includes the shared ARM-like unwind core, and finally exports thin personality-entry wrappers that forward to `__gnu_unwind_pr_common` with the right personality index. Execution is therefore shared-core-driven, with this file mainly providing target state layout and dispatch points.

## Dependencies
Direct includes: #include "unwind.h", #include "unwind-arm-common.inc". Depends on libgcc unwind ABI types and, for C6X, the shared ARM-like unwind support layer.

## Integration Points
It integrates with libgcc exception handling, especially personality routines, frame unwinding, and stack-state restoration during EH or backtracing.

## Risks
Unwind metadata decoding is brittle: a wrong register number, stack offset, or opcode interpretation can turn exceptions/backtraces into crashes or corrupted state.

## Test/Build Signals
Primary validation signal is passing exception-handling, forced-unwind, backtrace, and signal-frame unwind tests for the target.
