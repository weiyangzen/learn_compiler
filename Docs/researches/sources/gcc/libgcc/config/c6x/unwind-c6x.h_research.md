# Research: sources/gcc/libgcc/config/c6x/unwind-c6x.h

## Purpose
This header exposes the C6X unwind ABI contract used by the target unwinder and personality code. It binds the port to the shared ARM-like unwind interfaces, fixes register numbers, and supplies target-specific helpers such as typeinfo decoding and IP accessors.

## Important APIs/Data Structures
Notable macros/constants: UNWIND_C6X_H, UNWIND_STACK_REG, UNWIND_POINTER_REG, _Unwind_GetIP(context), _Unwind_SetIP(context,.

## Control Flow
This file is configuration-driven rather than execution-driven. Its control flow shows up indirectly when other libgcc sources include the header and expand the selected macros, aliases, or inline helpers.

## Dependencies
Direct includes: #include "unwind-arm-common.h". Depends on libgcc unwind ABI types and, for C6X, the shared ARM-like unwind support layer.

## Integration Points
This file is included by other target libgcc sources rather than linked as an object on its own. Its integration point is the build configuration: when the corresponding target sources are compiled, the macros or inline helpers here change symbol names, data layout, arithmetic policy, or code-generation conventions.

## Risks
Unwind metadata decoding is brittle: a wrong register number, stack offset, or opcode interpretation can turn exceptions/backtraces into crashes or corrupted state.

## Test/Build Signals
Primary validation signal is passing exception-handling, forced-unwind, backtrace, and signal-frame unwind tests for the target.
