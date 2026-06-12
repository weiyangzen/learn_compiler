# Research: sources/gcc/libgcc/config/pa/hpux-unwind.h

## Purpose
This header provides fallback unwinding support for PA on HP-UX, with extra logic for export stubs, relocation stubs, relocated return values, and signal-handler return sequences.

## Important APIs/Data Structures
The main hook is `pa_fallback_frame_state` via `MD_FALLBACK_FRAME_STATE_FOR`. Supporting pieces include `GetSSReg`, `GetSSRegAddr`, `UPDATE_FS_FOR_*` macros, and branch-immediate decoders `extract_17` and `extract_22`. The function consumes `ucontext` and machine-context structures from HP-UX headers.

## Control Flow
The function first sanitizes the return PC for value-relocation stubs, then checks for export stubs and relocation stubs and, when found, synthesizes a stub frame and recursively asks the generic unwinder for the caller state. It also detects cases where the saved return address itself points at an export stub and decodes the branch target to reach the true routine. After that it matches HP-UX signal-return sequences and maps saved general, floating-point, SAR, and PC state into `_Unwind_FrameState`, accounting for narrow versus wide register formats.

## Dependencies
It depends on HP-UX libc/ucontext headers, target macros such as `TARGET_64BIT` and `UseWideRegs`, PA instruction encodings, and generic libgcc unwinder entry points like `uw_update_context` and `uw_frame_state_for`.

## Integration Points
This header lets libgcc unwind through HP-UX-specific call veneers and signal trampolines that do not carry normal unwind metadata, which is essential for exceptions and backtraces on PA/HP-UX.

## Risks
The implementation is deeply ABI- and OS-specific. It relies on exact instruction sequences for multiple stub kinds and on HP-UX machine-context layouts that vary with 32-bit versus 64-bit and wide versus narrow register formats. The file also documents known omissions, including ignored high register halves and some control/status state.

## Test/Build Signals
Signals include successful inclusion only when HP-UX headers are available and runtime tests that unwind through export stubs, relocation stubs, and signal handlers on both 32-bit and 64-bit configurations where applicable.
