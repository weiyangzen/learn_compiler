# Research: sources/gcc/libgcc/config/i386/w32-unwind.h

## Purpose
Implements Windows 32-bit fallback unwinding for cases where GCC’s table-based unwinder encounters a kernel or signal-handler frame with no registered unwind metadata.

## Important APIs/Data Structures
Defines byte-pattern macros such as `SIG_PAT1`, `SIG_PAT2`, `SIG_SEH1`, `SIG_SEH2`, and `SIG_ALLOCA`, then exports `MD_FALLBACK_FRAME_STATE_FOR` as `i386_w32_fallback_frame_state`. It reasons about `EXCEPTION_POINTERS`, `CONTEXT`, and `_Unwind_FrameState`.

## Control Flow
The fallback path inspects bytes around the saved PC to decide whether the frame looks like a Win32 signal trampoline, SEH path, or stack-probing helper. It then recovers a `CONTEXT` pointer from expected stack slots, sets the CFA from saved ESP/EBP state, records saved register offsets from the Windows context record, and synthesizes a return-address column so unwinding can continue.

## Dependencies
Depends on `<windows.h>` for Win32 types when not building MinGW64, plus libgcc unwind internals supplied by the including DWARF2 unwinder.

## Integration Points
This header plugs directly into the x86 Windows DWARF unwinder and matters when GCC-generated code uses signal emulation or SEH-adjacent control transfers that leave GCC without FDE coverage.

## Risks
The implementation relies on experimentally observed byte patterns and fixed stack offsets for `EXCEPTION_POINTERS` or `CONTEXT`. Alternative CRTs or handler prologue changes could defeat recognition.

## Test/Build Signals
Build signals are the `!__MINGW64__` guard and successful inclusion in 32-bit Windows libgcc builds. Runtime signals are correct exception propagation across Win32 signal and SEH entry paths.
