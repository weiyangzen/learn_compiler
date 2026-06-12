# Research: sources/gcc/libgcc/config/i386/sfp-machine.h

## Purpose
Acts as the top-level x86 soft-fp configuration header, selecting the 32-bit or 64-bit subconfiguration, defining compare-result conventions, NaN policy, aliasing support, and hard-float exception integration.

## Important APIs/Data Structures
- `CMPtype` is derived from the target's `__libgcc_cmp_return__` mode.
- The header includes either the 32-bit or 64-bit x86 soft-fp subheader.
- `FP_HANDLE_EXCEPTIONS` routes accumulated soft-fp exception bits into `__sfp_handle_exceptions` on hard-float builds.

## Control Flow
The header first establishes shared compare-result and NaN-sign policy, then includes the architecture-width-specific subheader and finally layers in hard-float exception and aliasing behavior.

## Dependencies
Depends on the x86 soft-fp subheaders, x87/MXCSR environment conventions, and Mach-O versus ELF aliasing differences.

## Integration Points
It is the umbrella policy header consumed by x86 soft-fp helper implementations and compare-wrapper sources.

## Risks
Because it centralizes many policy choices, small changes ripple widely across compare return values, NaN propagation, exception delivery, and alias semantics.

## Test/Build Signals
Build signal is successful compilation of x86 soft-fp helpers across Linux, Darwin, and Windows variants. Runtime signal is correct compare return values, exception delivery, and alias behavior.
