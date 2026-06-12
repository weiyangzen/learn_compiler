# Research: sources/gcc/libgcc/unwind-seh.c

## Purpose
This file implements libgcc’s Structured Exception Handling (SEH) unwinder integration for 64-bit Windows targets. It maps Windows exception-dispatch state into GCC’s `_Unwind_*` model and forwards language decisions to GCC personality routines.

## Important APIs/Data Structures
- Defines GCC-specific SEH status codes: `STATUS_GCC_THROW`, `STATUS_GCC_UNWIND`, and `STATUS_GCC_FORCED`.
- `struct _Unwind_Context` stores CFA, return address, two EH data registers, and a dispatcher context.
- Core entry points include `_GCC_specific_handler`, `_Unwind_RaiseException`, `_Unwind_Resume`, `_Unwind_ForcedUnwind`, `_Unwind_Resume_or_Rethrow`, `_Unwind_DeleteException`, and `_Unwind_Backtrace`.

## Control Flow
- `_GCC_specific_handler` is the key bridge: it inspects Windows exception flags/codes, constructs a GCC unwind context, decides whether the call is phase 1, phase 2, forced unwind, or a colliding unwind, and forwards to the passed-in GCC personality routine.
- During target unwinds it may call `RtlUnwindEx` to transfer control to a chosen frame/IP while preserving GCC EH payload registers.
- `_Unwind_RaiseException` and friends synthesize SEH exceptions carrying GCC exception headers in `ExceptionInformation`.
- Backtrace and context accessor routines expose just enough state for GCC personalities and tracing callbacks.

## Dependencies
- Compiles only for `__SEH__` without SJLJ and currently hard-errors unless `__x86_64__`.
- Depends on Windows runtime types/APIs such as `PEXCEPTION_RECORD`, `RtlLookupFunctionEntry`, and `RtlUnwindEx`.

## Integration Points
- Works with `unwind-c.c` via `__gcc_personality_seh0`/`__gcc_personality_imp`.
- Provides the Windows-specific implementation of the otherwise generic `_Unwind_*` ABI.

## Risks
- GCC’s two-phase model does not match SEH’s native flow, so this file contains delicate translation logic around colliding exceptions and target frames.
- Register payload handling is intentionally minimal (`reg[2]`), matching GCC EH data-register conventions rather than arbitrary machine state.

## Test/Build Signals
- Relevant only on x86_64 Windows SEH builds.
- Useful signals are cross-language throw/catch tests, cleanup execution during unwind, forced-unwind behavior, and backtraces through SEH frames.
