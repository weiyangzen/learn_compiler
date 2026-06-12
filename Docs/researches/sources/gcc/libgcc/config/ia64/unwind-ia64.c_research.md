# Research: sources/gcc/libgcc/config/ia64/unwind-ia64.c

## Purpose
Implements the main IA-64 libgcc unwinder: descriptor decoding, register-stack handling, frame-state synthesis, context update/install logic, and the public `_Unwind_*` API surface used by exception propagation and backtracing.

## Important APIs/Data Structures
Key data structures are `_Unwind_Context`, `_Unwind_FrameState`, `unw_reg_info`, `unw_reg_state`, and `unw_labeled_state`. Important helper groups include descriptor decoders, register-stack engine helpers, register accessors, frame-state production, and context transition helpers.

## Control Flow
The unwinder locates an unwind table entry for the current PC, parses the unwind descriptor stream into a frame-state record, resolves spill locations and save times, and then rewrites the logical unwind context so the caller frame becomes current. Separate RSE helpers compute RNAT boundaries, skip stacked registers, and copy alternate backing stores. Public `_Unwind_*` routines expose register and IP access and include the generic exception-flow logic from `unwind.inc`.

## Dependencies
Depends on `unwind-ia64.h`, `ia64intrin.h`, optional MD extensions from `md-unwind-support.h`, and a platform-specific `_Unwind_FindTableEntry` implementation from Linux or VMS support files.

## Integration Points
This is the core integration point for all IA-64 EH behavior in libgcc. Linux and VMS headers plug fallback or ABI-specific frame handling into this engine.

## Risks
The file is architecturally dense and stateful. Risks include descriptor-decoding bugs, incorrect register-stack reconstruction, emergency-buffer allocation corner cases, and platform-hook mismatches that can yield silent mis-unwinds or crashes.

## Test/Build Signals
Build signals are the large set of public `_Unwind_*` exports and successful inclusion of `unwind.inc`. Runtime signals are correct exception propagation, forced unwind, backtrace accuracy, and context installs.
