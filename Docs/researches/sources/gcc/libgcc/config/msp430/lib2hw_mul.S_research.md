# Research: sources/gcc/libgcc/config/msp430/lib2hw_mul.S

## Purpose
This assembly file exposes MSP430 hardware-multiplier-backed libgcc entry points. It maps GCC helper names and both software and hardware EABI names onto implementations that drive the target multiplication peripherals directly.

## Important APIs/Data Structures
The file is built around assembler macros such as start_func, end_func, fake_func, mult16, mult1632, mult32, and 3 more and exports a large family of entry points like none. The macros describe operand registers, hardware multiplier register addresses, interrupt masking policy, and section-per-function layout for linker garbage collection.

## Control Flow
Each generated function saves interrupt state, disables interrupts to make the peripheral access atomic, loads operands into the correct multiplier or MAC registers, reads back the result words, and returns with the proper `RET[I|A]` form. Some entry points are only forwarding shims that branch to a software implementation when no direct hardware mapping is provided.

## Dependencies
It depends on the MSP430 hardware multiplier register interface, the EABI naming scheme, and target macros that describe the code model and hardware capabilities.

## Integration Points
When linked ahead of the generic software multiply routines, this file effectively upgrades compiler-generated multiply helpers to hardware-backed implementations.

## Risks
Because the file temporarily disables interrupts, it changes latency and atomicity characteristics. It is also easy to introduce incorrect register-address pairings or mismatched alias names across the many generated entry points.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
