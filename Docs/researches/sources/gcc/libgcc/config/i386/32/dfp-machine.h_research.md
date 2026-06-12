# Research: sources/gcc/libgcc/config/i386/32/dfp-machine.h

## Purpose
Implements decimal floating-point rounding-mode access for 32-bit x86 hard-float builds, synchronizing x87 control-word rounding with MXCSR rounding when SSE is available.

## Important APIs/Data Structures
- `DFP_GET_ROUNDMODE` reads and masks the x87 control word.
- `DFP_SET_ROUNDMODE(round)` updates x87 state and, on SSE-capable CPUs, mirrors the change into MXCSR.

## Control Flow
The getter snapshots the x87 control word. The setter rewrites the x87 rounding bits and then conditionally rewrites MXCSR rounding bits after checking CPU SSE support.

## Dependencies
Depends on x87 control-word instructions, MXCSR access instructions, and `__builtin_cpu_supports`.

## Integration Points
Included by the higher-level x86 decimal-float configuration header used by libbid helpers.

## Risks
Keeping x87 and SSE state in sync is subtle; partial updates would make rounding depend on which execution unit a helper uses.

## Test/Build Signals
Build signal is successful assembly on 32-bit hard-float x86. Runtime signal is rounding-sensitive decimal-float coverage on SSE and non-SSE paths.
