# Research: sources/gcc/libgcc/unwind.inc

## Purpose
This include file contains the generic two-phase unwinding state machine shared by multiple back ends (`unwind-dw2.c`, `unwind-sjlj.c`, and historically others). It defines the high-level `_Unwind_*` API behavior once a backend provides frame-state and context operations.

## Important APIs/Data Structures
- Implements `_Unwind_RaiseException`, `_Unwind_ForcedUnwind`, `_Unwind_Resume`, `_Unwind_Resume_or_Rethrow`, `_Unwind_DeleteException`, and `_Unwind_Backtrace`.
- Internal helpers `_Unwind_RaiseException_Phase2` and `_Unwind_ForcedUnwind_Phase2` drive cleanup/handler transfer.
- Operates on backend-defined `_Unwind_Context`, `_Unwind_FrameState`, and helper hooks such as `uw_frame_state_for`, `uw_update_context`, `uw_advance_context`, `uw_init_context`, `uw_install_context`, and `uw_identify_context`.

## Control Flow
- `_Unwind_RaiseException` performs phase 1 search by walking frames until a personality returns `_URC_HANDLER_FOUND`.
- It stores the handler identity in `exc->private_2`, resets the forced-unwind marker, restarts from the throw site, and enters phase 2.
- `_Unwind_RaiseException_Phase2` walks again, this time invoking personalities with `_UA_CLEANUP_PHASE` and installing context once the designated handler frame is reached.
- Forced unwinds use `_Unwind_ForcedUnwind_Phase2`, which calls the stop function on every frame and adds `_UA_FORCE_UNWIND`/`_UA_END_OF_STACK` flags as needed.
- `_Unwind_Resume` chooses normal or forced phase-2 continuation based on `exc->private_1`.
- `_Unwind_Backtrace` repeatedly queries frame state and invokes the trace callback without running cleanups.

## Dependencies
- Requires the including backend to provide all low-level frame/context primitives and any platform-specific `_Unwind_Frames_*` macros.

## Integration Points
- It is the shared policy layer above backend-specific metadata lookup and below language personalities.
- This design keeps DWARF and SJLJ backends behaviorally aligned.

## Risks
- The file assumes backend helpers obey strict contracts; a backend bug in context identity or frame advancement will surface as phase confusion here.
- Exception-private fields are overloaded for handler identity versus stop-callback state, so mismatched backend conventions break resume/rethrow paths.

## Test/Build Signals
- Any unwind conformance test that exercises search, cleanup, forced unwind, resume, rethrow, or backtrace validates this include.
- Because it is included into multiple sources, build success across those back ends is itself a useful signal.
