# Research: sources/gcc/libgcc/config/i386/dfp-machine.h

## Purpose
Acts as the top-level x86 decimal floating-point configuration header, dispatching to the 32-bit, 64-bit, or generic soft-float backend and adding helpers that temporarily force round-to-nearest when libbid requires it.

## Important APIs/Data Structures
- Include-time dispatch chooses the generic soft-float or the x86 hard-float backend.
- `DFP_INIT_ROUNDMODE` snapshots the caller's mode and forces round-to-nearest when needed.
- `DFP_RESTORE_ROUNDMODE` restores the saved mode afterward.

## Control Flow
On soft-float builds the header defers entirely to the generic configuration. On hard-float x86 it includes the x86-specific machinery and wraps decimal helper execution in round-mode save/normalize/restore logic.

## Dependencies
Depends on the x86 soft-fp configuration headers and the libbid expectation that helper code may temporarily override the hardware rounding mode.

## Integration Points
This is the integration layer between x86 floating-point execution state and generic decimal-float helper source.

## Risks
Leaking a modified rounding mode outside the helper path would corrupt surrounding code, and the split soft-float/hard-float include paths are easy to skew in multilib builds.

## Test/Build Signals
Build signal is correct include-path selection in each x86 multilib. Runtime signal is decimal-float correctness under non-nearest caller rounding modes with proper restoration afterward.
