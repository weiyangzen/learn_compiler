# Research: sources/gcc/libgcc/config/i386/32/sfp-machine.h

## Purpose
Specializes generic soft-fp for 32-bit x86, including inline-assembly fraction arithmetic, x87 rounding-state capture, and NaN layout choices for extended formats.

## Important APIs/Data Structures
- Inline-assembly macros implement multiword add/subtract and carry propagation.
- Kernel-selection macros choose generic multiply/divide algorithms for S/D/Q precision.
- Hard-float rounding support captures the x87 control word for later soft-fp logic.

## Control Flow
Generic soft-fp sources include this header and expand its arithmetic macros directly in helper bodies. On hard-float builds the header also records the current x87 control word so later macros can inspect rounding and trap-mask state.

## Dependencies
Depends on x86 inline assembly conventions, GCC mode typedefs, and the shared soft-fp macro vocabulary.

## Integration Points
This file is a low-level policy layer consumed by x86 soft-fp helper implementations.

## Risks
The manual register constraints and padded extended-format layout are delicate ABI details; a small macro change can silently break carry propagation or representation handling.

## Test/Build Signals
Build signal is successful soft-fp helper compilation. Runtime signal is correctness for long-double and multiword fraction corner cases.
