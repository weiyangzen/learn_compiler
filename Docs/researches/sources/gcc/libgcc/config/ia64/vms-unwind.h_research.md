# Research: sources/gcc/libgcc/config/ia64/vms-unwind.h

## Purpose
Implements IA-64 OpenVMS fallback unwinding for exception-dispatcher and interrupted-user contexts that are not safely handled by ordinary unwind descriptors.

## Important APIs/Data Structures
Defines `MD_UNW_COMPATIBLE_PERSONALITY_P`, `MD_FALLBACK_FRAME_STATE_FOR`, local aliases such as `uw_reg`, `uw_loc`, `fp_reg`, and the main helper `ia64_vms_fallback_frame_state`. It interacts with `INVO_CONTEXT_BLK`, `CHFCTX`, `CHF$MECH_ARRAY`, `CHF64$SIGNAL_ARRAY`, and `INTSTK`.

## Control Flow
The function initializes a VMS invocation context, walks up frames until it finds the dispatcher frame corresponding to the unwind target, extracts mechanism arrays and interrupt-stack records, then repoints the GCC unwind context at saved general, floating-point, branch, and application-register locations from the interrupted user context. It may optionally attempt alternate backing-store copying and synthesizes RP/PFS save locations so the generic unwinder can continue.

## Dependencies
Depends on numerous VMS runtime libraries and headers, optional `EH_DEBUG` tracing, and IA-64 register-stack helpers supplied by `unwind-ia64.c`.

## Integration Points
This header is the VMS counterpart to `linux-unwind.h`, plugging into the generic IA-64 unwinder when platform-specific fallback logic is needed for dispatcher frames.

## Risks
The implementation is intricate and deeply tied to VMS internal data structures. Risks include stale assumptions about dispatcher-stack layout and backing-store copy heuristics.

## Test/Build Signals
Build signals are successful inclusion against VMS headers and libraries. Runtime signals come from correctly unwinding through condition handlers, dispatcher frames, and interrupted contexts.
