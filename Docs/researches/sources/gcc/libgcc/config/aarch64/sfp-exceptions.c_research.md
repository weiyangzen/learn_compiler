# Research: sources/gcc/libgcc/config/aarch64/sfp-exceptions.c

## Purpose
This file raises hardware floating-point exception status bits on AArch64 in response to soft-fp exception flags.

## Important APIs/Data Structures
The exported function is `__sfp_handle_exceptions(int _fex)`. Important constants are the `FP_EX_*` bits defined by `sfp-machine.h`, and the file uses local floating-point constants to trigger specific FPSR conditions.

## Control Flow
For each flagged exception type, the function executes a floating-point instruction crafted to provoke that exception class, then reads `fpsr` to force completion. Invalid uses `0/0`, divide-by-zero uses `1/0`, overflow adds `FLT_MAX` and `1e32f`, underflow multiplies `FLT_MIN` by itself, and inexact subtracts `1` from `FLT_MAX`.

## Dependencies
It depends on `sfp-machine.h` for the exception mask definitions and on AArch64 floating-point/FPSR instructions being available.

## Integration Points
`sfp-machine.h` wires this function into the generic soft-fp machinery through `FP_HANDLE_EXCEPTIONS`.

## Risks
The implementation assumes the chosen arithmetic patterns reliably raise the intended flags on the target FP environment. It also ignores the read `fpsr` value, using the read only as a sequencing side effect.

## Test/Build Signals
Useful signals are hardware FPSR bits changing as expected when soft-fp requests each exception class. Build success requires the target permitting inline FP assembly in this runtime.
