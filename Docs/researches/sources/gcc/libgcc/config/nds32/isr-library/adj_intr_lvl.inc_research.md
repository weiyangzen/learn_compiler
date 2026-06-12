# Research: sources/gcc/libgcc/config/nds32/isr-library/adj_intr_lvl.inc

## Purpose
This include fragment defines the `ADJ_INTR_LVL` macro used by first-level NDS32 exception and interrupt handlers. Its job is to reprogram `PSW` so nested or nested-ready handlers re-enable interrupts at the correct priority.

## Important APIs/Data Structures
The only API is the assembler macro `ADJ_INTR_LVL`, parameterized by configuration macros such as ADJ_INTR_LVL. It reads and writes the `PSW` special register and may set `PSW.AEN` when DSP or zero-overhead-loop extensions are present.

## Control Flow
The macro has three compile-time behaviors: nested handlers subtract one from `PSW`, nested-ready handlers subtract two, and non-nested handlers only touch `AEN` when required. All paths are straight-line register manipulation.

## Dependencies
It depends on the surrounding ISR source including it with the right nesting and extension macros defined.

## Integration Points
Every first-level exception or interrupt handler in this file set uses `ADJ_INTR_LVL` just before transferring control to the second-level software handler.

## Risks
Interrupt-level manipulation is extremely configuration-sensitive. A wrong `PSW` decrement or missed `AEN` bit can produce nested-interrupt failures that only appear under load.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
