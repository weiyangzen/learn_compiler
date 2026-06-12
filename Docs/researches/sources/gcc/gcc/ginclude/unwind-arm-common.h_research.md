# Research: sources/gcc/gcc/ginclude/unwind-arm-common.h

## Purpose
This header defines the public ARM EABI/C6X unwinder interface shared by runtime unwinding code and personality routines. It exposes ABI data types, unwind state enums, control blocks, register access APIs, and stack-walking entry points.

## Important APIs/Data Structures
- Fundamental word and pointer typedefs such as `_Unwind_Word`, `_Unwind_Ptr`, `_uw`, `_uw64`, `_uw16`, `_uw8`.
- Enums: `_Unwind_Reason_Code`, `_Unwind_State`, `_Unwind_VRS_RegClass`, `_Unwind_VRS_DataRepresentation`, `_Unwind_VRS_Result`.
- Core structures: `_Unwind_Control_Block` with unwinder/barrier/cleanup/personality caches, and `__gnu_unwind_state`.
- APIs: `_Unwind_RaiseException`, `_Unwind_Resume`, `_Unwind_Resume_or_Rethrow`, `_Unwind_ForcedUnwind`, `_Unwind_Backtrace`, `_Unwind_VRS_{Get,Set,Pop}`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, `_Unwind_GetCFA`, `__gnu_unwind_frame`, `__gnu_unwind_execute`.
- Inline helpers: `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetIPInfo`.

## Control Flow
The file is primarily declarative. It defines the ABI contract, then provides small inline helpers that fetch/set core registers through the VRS APIs. Actual unwind control flow lives in runtime implementations, but the exposed protocol is phase-based: raise or force an unwind, consult personality routines, walk frames, and install or resume contexts.

## Dependencies
It depends on GCC attributes such as `__mode__`, `noreturn`, and on runtime implementations of the declared unwind functions. It is wrapped in `extern "C"` for C++ consumers.

## Integration Points
This header is a runtime ABI boundary between generated code, exception handling runtimes, personality routines, and backtrace/unwind libraries. It also aliases `_Unwind_Exception` to `_Unwind_Control_Block`, which is an important contract point for language runtimes.

## Risks
This is ABI-sensitive code. Field layout, alignment, enum values, and helper semantics must stay compatible with the ARM unwinding specification and runtime implementations. Any silent drift here would break exception propagation or backtraces across object boundaries.

## Test/Build Signals
Compile-time signals come from runtime and libgcc builds. Stronger validation comes from cross-language exception tests, forced unwind tests, and backtrace/unwind integration on ARM/C6X targets. ABI breakage tends to show up as runtime failures rather than simple compile errors.
