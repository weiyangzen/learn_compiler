# Research: sources/gcc/libgcc/config/rs6000/sfp-exceptions.c

## Purpose
Raises the appropriate hardware floating-point exception flags for software-emulated operations by executing representative scalar FP instructions on PowerPC.

## Important APIs/data structures
- Exports `__sfp_handle_exceptions`.
- Uses exception bits such as `FP_EX_INVALID`, `FP_EX_DIVZERO`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, and `FP_EX_INEXACT` from `sfp-machine.h`.

## Control flow
- For each requested exception bit, executes one floating-point instruction sequence chosen to raise that hardware exception type, using preloaded constants like `DBL_MAX`, `DBL_MIN`, `0.0`, and `1.0`.
- The whole file is compiled out under `__NO_FPRS__`.

## Dependencies
- Includes `sfp-machine.h`.
- Requires access to standard PowerPC FPU instructions such as `fdiv`, `fadd`, `fmul`, and `fsub`.

## Integration points
- Called by soft-fp-based IEEE-128 routines when they need to mirror hardware exception flag side effects on pre-ISA-3.0 systems.

## Risks
- It intentionally triggers exceptions via side-effect instructions, so any change in instruction selection could alter which flags are raised.
- Only applicable when FPRs exist and are usable from the emulation context.

## Test/build signals
- Validation should inspect FPSCR exception bits after software-emulated operations that are expected to signal invalid, divide-by-zero, overflow, underflow, or inexact results.

