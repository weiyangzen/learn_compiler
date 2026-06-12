# Research: sources/gcc/libgcc/config/ia64/sfp-exceptions.c

## Purpose
Raises IA-64 floating-point exceptions on demand for the soft-fp runtime by executing representative hardware instructions that trigger the requested architectural condition bits.

## Important APIs/Data Structures
Exports `__sfp_handle_exceptions(int _fex)` and interprets the exception mask constants from `sfp-machine.h`, such as `FP_EX_INVALID`, `FP_EX_DIVZERO`, `FP_EX_OVERFLOW`, `FP_EX_UNDERFLOW`, and `FP_EX_INEXACT`.

## Control Flow
The function checks each exception bit independently. For invalid and divide-by-zero it emits `frcpa` forms that provoke the hardware fault condition. For overflow, underflow, and inexact it seeds a double with extreme constants and applies arithmetic instructions chosen to generate the corresponding status flags.

## Dependencies
Depends on `sfp-machine.h` for bit definitions and on IA-64 inline assembly support for precise FP instructions.

## Integration Points
Integrated into soft-fp emulation so software arithmetic can synchronize its exception behavior with the processor status flags expected by the rest of the runtime.

## Risks
This code assumes the chosen instructions still map cleanly to the desired exception classes under the active FPSR configuration. Environment changes from other startup objects can alter visible behavior.

## Test/Build Signals
Build signals are ordinary compilation into the soft-fp support library. Runtime validation comes from soft-fp operations setting the same exception state as hardware operations on the same target.
