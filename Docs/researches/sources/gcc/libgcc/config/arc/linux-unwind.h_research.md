# Research: sources/gcc/libgcc/config/arc/linux-unwind.h

## Purpose
Provides ARC Linux-specific DWARF2 unwinding hooks for signal frames and frame-context updates. It lets libgcc recover register state across kernel-delivered signal trampolines.

## Important APIs/Data Structures
Defines `enum registers_stack_order`, `struct register_position`, the global `register_id_for_index[]`, the macro hooks `MD_FALLBACK_FRAME_STATE_FOR` and `MD_FROB_UPDATE_CONTEXT`, and two functions: `arc_fallback_frame_state` and `arc_frob_update_context`. It also encodes instruction-pattern constants such as `MOV_R8_139`, `TRAP_S_J_S_BLINK`, and `SWI`.

## Control Flow
`arc_fallback_frame_state` pattern-matches the signal trampoline instruction sequence at the return address, locates the saved `sigcontext`, populates `_Unwind_FrameState` offsets for every register listed in `linux-unwind-reg.def`, and marks the frame as a signal frame. `arc_frob_update_context` then patches the unwind context so register 27 (`fp`) is available even when unsaved or undefined in normal unwind info.

## Dependencies
Depends on `linux-unwind-reg.def`, `<signal.h>`, `<asm/unistd.h>`, libgcc unwind internals, and ARC endianness/architecture macros. It is tightly coupled to Linux kernel `sigcontext` and trampoline layout.

## Integration Points
This header is included by libgcc unwind support on ARC Linux so that generic DWARF unwinding can recognize signal-return frames. It also ensures frame-pointer recovery for contexts where regular unwind info omits `fp`.

## Risks
Kernel trampoline instruction changes or `sigcontext` layout changes would break the pattern match and produce end-of-stack instead of a recovered frame. The use of a global writable `register_id_for_index` array in a header is also unusual and depends on expected inclusion patterns.

## Test/Build Signals
Successful unwinding through signal handlers on ARC Linux is the critical runtime signal. Build validation should cover both endianness configurations, ARC700 versus non-ARC700 trampoline checks, and cases where frame-pointer recovery is necessary.
