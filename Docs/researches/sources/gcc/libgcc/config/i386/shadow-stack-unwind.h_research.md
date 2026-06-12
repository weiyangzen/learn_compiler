# Research: sources/gcc/libgcc/config/i386/shadow-stack-unwind.h

## Purpose
Overrides libgcc unwind helper macros so DWARF2 exception unwinding stays consistent with Intel CET shadow stacks on x86 and x86-64. It adds shadow-stack pointer maintenance and return-address validation during phase-2 unwinding.

## Important APIs/Data Structures
Important macros are `_Unwind_Frames_Extra(x)` and `_Unwind_Frames_Increment(exc, context, frames)`. They use `_get_ssp`, `_inc_ssp`, `_Unwind_GetIP`, and `_Unwind_IsSignalFrame` to synchronize architectural and shadow stack state.

## Control Flow
The code first checks whether shadow-stack support is active. The x86-64 branch increments the frame count and validates the shadow-stack return address for catchable, non-signal frames. The i386 branch scans for CET restore tokens on signal frames, adjusts frame counting for restore-token padding, and otherwise validates return addresses using 4-byte slots.

## Dependencies
Depends on `<x86gprintrin.h>` for CET intrinsics and on surrounding unwinder macros and types such as `_Unwind_Word` and `_URC_FATAL_PHASE2_ERROR`.

## Integration Points
Consumed by x86 libgcc unwind code as an MD override layer, especially when unwinding through signal handlers under CET-enabled Linux kernels.

## Risks
The logic is tightly coupled to kernel signal-frame and restore-token layout. ABI drift could cause false corruption reports or leave shadow and regular stacks inconsistent.

## Test/Build Signals
There are no standalone tests in this file; signals come from successful x86 libgcc builds and correct runtime EH behavior through normal and signal frames on CET-capable systems.
