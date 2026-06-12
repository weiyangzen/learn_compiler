# Research: sources/gcc/libgcc/config/or1k/linux-unwind.h

## Purpose
This header adds Linux signal-frame fallback unwinding support for OpenRISC.

## Important APIs/Data Structures
The key hooks are `or1k_fallback_frame_state` via `MD_FALLBACK_FRAME_STATE_FOR` and `or1k_frob_update_context` via `MD_FROB_UPDATE_CONTEXT`. A local `rt_sigframe` wrapper exposes `siginfo_t` plus `ucontext_t`, and the function walks `struct sigcontext`.

## Control Flow
`or1k_fallback_frame_state` checks the saved return address for the two-word `rt_sigreturn` trampoline sequence, rejects null CFA, then locates the signal frame at `context->cfa`. It rebuilds the CFA from saved `gpr[1]`, marks general registers `2..31` and saved PC as restored from offsets in `sigcontext`, sets the return-address column to 32, and marks the frame as a signal frame. `or1k_frob_update_context` independently recognizes the same trampoline and marks the context as a signal frame when the kernel did not set the expected flag.

## Dependencies
It depends on Linux `signal.h`, `sys/ucontext.h`, kernel signal-frame layout, and libgcc unwinder internals.

## Integration Points
The generic unwinder calls these hooks when an FDE is missing or when the context needs signal-frame annotation, allowing backtraces and exceptions to cross OR1K signal handlers.

## Risks
The code hardcodes instruction encodings for the Linux trampoline and assumes a stable sigcontext layout. Any kernel ABI change would break fallback unwinding. It also leaves register 1 as the CFA base rather than a restored saved register entry, which is correct but easy to mishandle if generalized.

## Test/Build Signals
Signals include successful header inclusion when libc headers are available and runtime backtrace or exception tests that cross a signal handler and confirm restoration of PC and GPR state.
