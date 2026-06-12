# Research: sources/gcc/libgcc/config/c6x/pr-support.c

## Purpose
This file implements the C6X personality-routine support layer. It decodes compact unwind opcodes from exception tables, restores register state into the virtual register set, and provides helpers that GCC personality routines use to interpret landing-pad metadata.

## Important APIs/Data Structures
Key structs/types: typedef struct _ZSt9type_info type_info; /* This names C++ type_info type */, typedef struct. Notable macros/constants: R_A0, R_A1, R_A2, R_A3, R_A4, R_A5, R_A6, R_A7, R_A8, R_A9.

## Control Flow
The main flow starts by reading unwind words/bytes from the exception table, then dispatches on opcode classes in `__gnu_unwind_execute`. Register-pop helpers rebuild scalar or paired registers from the virtual stack image, `__gnu_unwind_frame` seeds the byte-stream state from `ucbp->pr_cache.ehtp`, and the helper accessors expose region/data bases for personality code.

## Dependencies
Direct includes: #include "unwind.h". Depends on libgcc unwind ABI types and, for C6X, the shared ARM-like unwind support layer.

## Integration Points
It integrates with libgcc exception handling, especially personality routines, frame unwinding, and stack-state restoration during EH or backtracing.

## Risks
Unwind metadata decoding is brittle: a wrong register number, stack offset, or opcode interpretation can turn exceptions/backtraces into crashes or corrupted state.

## Test/Build Signals
Primary validation signal is passing exception-handling, forced-unwind, backtrace, and signal-frame unwind tests for the target.
