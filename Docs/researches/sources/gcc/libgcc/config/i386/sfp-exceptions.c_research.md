# Research: sources/gcc/libgcc/config/i386/sfp-exceptions.c

## Purpose
Bridges soft-fp exception bits to the real x86 floating-point environment by either forcing hardware operations that raise flags or rewriting the x87 environment directly.

## Important APIs/Data Structures
- `struct fenv` mirrors the x87 environment layout used by `fnstenv` and `fldenv`.
- `__math_force_eval_div` forces actual floating-point evaluation in SSE or x87 registers.
- `__sfp_handle_exceptions` translates `FP_EX_*` bits into real hardware status effects.

## Control Flow
The handler checks each soft-fp exception bit in turn and either triggers a carefully chosen division or patches the stored x87 status word before restoring it and issuing `fwait`.

## Dependencies
Depends on `sfp-machine.h`, x87 environment instructions, and knowledge of whether the build uses SSE math or x87 register constraints.

## Integration Points
This file is called from the x86 soft-fp runtime only when a helper has accumulated nonzero exception bits.

## Risks
The x87 environment layout and bit manipulation are architecture-sensitive, so packing or ABI mistakes here silently misreport exceptions.

## Test/Build Signals
Build signal is successful hard-float compilation and linkage. Runtime signal is that soft-fp helpers raise the same observable exceptions as equivalent hardware operations.
