# Research: sources/gcc/libgcc/config/i386/64/dfp-machine.h

## Purpose
Implements decimal floating-point rounding-mode access for 64-bit x86 through MXCSR alone. Because x86-64 assumes SSE support, libbid decimal helpers can manage rounding entirely through the vector control register.

## Important APIs/Data Structures
- `DFP_GET_ROUNDMODE` reads MXCSR and masks the rounding bits.
- `DFP_SET_ROUNDMODE(round)` rewrites the MXCSR rounding bits.

## Control Flow
The getter snapshots MXCSR into a temporary and extracts the rounding bits. The setter clears the current rounding mode, ORs in the requested one, and writes MXCSR back.

## Dependencies
Depends on MXCSR access instructions and the x86-64 hard-float environment.

## Integration Points
This header is included by the top-level x86 decimal-float configuration layer used by x86-64 libbid helper builds.

## Risks
Any mismatch between the generic rounding-mask constants and MXCSR bit positions would silently corrupt decimal helper behavior.

## Test/Build Signals
Build signal is successful assembly of MXCSR accesses. Runtime signal is rounding-sensitive decimal-float coverage on x86-64.
