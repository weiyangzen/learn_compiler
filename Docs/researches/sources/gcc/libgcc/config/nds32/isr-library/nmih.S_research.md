# Research: sources/gcc/libgcc/config/nds32/isr-library/nmih.S

## Purpose
This file defines the weak NDS32 non-maskable-interrupt hook slot. It is data, not executable code, and defaults the NMI handler pointer to zero.

## Important APIs/Data Structures
The important object symbol is _nds32_nmih in section .nds32_nmih. The object is a single word that reset logic can load to discover an optional NMI continuation handler.

## Control Flow
There is no local control flow. Other runtime code reads this word during reset or warm-boot decision logic.

## Dependencies
It depends on the reset handler expecting `_nds32_nmih` to exist as a weak object symbol.

## Integration Points
The NDS32 reset code consults this symbol when deciding whether a nonzero stack pointer represents an NMI or warm-boot resume path.

## Risks
Because the default value is zero, forgetting to override the slot silently disables the custom NMI path.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
