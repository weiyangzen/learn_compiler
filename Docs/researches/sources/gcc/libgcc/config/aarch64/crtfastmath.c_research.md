# Research: sources/gcc/libgcc/config/aarch64/crtfastmath.c

## Purpose
This startup fragment enables “fast math” behavior on AArch64 by setting the FPCR flush-to-zero bit during process initialization.

## Important APIs/Data Structures
The only API is the constructor `set_fast_math`. The relevant hardware data item is FPCR, accessed through the `_FPU_SETCW` inline-assembly macro and the constant `_FPU_FPCR_FZ`.

## Control Flow
At load time the constructor executes one `msr fpcr, <value>` write that sets flush-to-zero while leaving rounding at nearest and exceptions disabled according to the file comment.

## Dependencies
It depends on constructor support and on the AArch64 assembler accepting `msr fpcr`.

## Integration Points
This file is a target-specific startup helper analogous to the Alpha fast-math constructor and is selected into runtime startup when GCC’s build chooses it.

## Risks
Because it changes process-global FP state at startup, it can affect all later floating-point code, not just libgcc routines. That is intentional but can surprise code expecting strict IEEE subnormal handling.

## Test/Build Signals
A useful signal is reading FPCR after constructors and seeing the flush-to-zero bit set. Build success is simply constructor-enabled compilation for the target.
