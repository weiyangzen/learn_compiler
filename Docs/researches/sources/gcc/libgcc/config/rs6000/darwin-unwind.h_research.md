# Research: sources/gcc/libgcc/config/rs6000/darwin-unwind.h

## Purpose
Hooks the Darwin-specific fallback frame-state routine into libgcc unwinding for 32-bit PowerPC Darwin.

## Important APIs/data structures
- Defines `MD_FALLBACK_FRAME_STATE_FOR(CONTEXT, FS)` to call `_Unwind_fallback_frame_state_for`.

## Control flow
- If the fallback routine returns true, the macro maps that to `_URC_NO_REASON`; otherwise it reports `_URC_END_OF_STACK`.

## Dependencies
- Only active when `!__LP64__`.
- Depends on an external `_Unwind_fallback_frame_state_for` implementation, supplied by `darwin-fallback.c`.

## Integration points
- Bridges generic unwinder machinery to the Darwin-specific fallback frame recognizer.

## Risks
- Minimal local logic; correctness depends on matching the right fallback implementation for the target mode.

## Test/build signals
- Build should confirm the macro is only active on 32-bit Darwin PowerPC.
- Runtime signal-frame unwinding is the real validation path.

