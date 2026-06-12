# Research: sources/gcc/libgcc/config/nds32/isr-library/jmptbl_vid21.S

## Purpose
This file defines the weak jump-table slot for NDS32 vector id 21. It gives the ISR library a per-vector object symbol that can be overridden or filled in by the final link.

## Important APIs/Data Structures
The relevant object symbol is _nds32_jmptbl_21 in section .nds32_jmptbl.21. The data structure is a single word initialized to zero, representing the second-level handler address for this vector.

## Control Flow
There is no executable control flow. First-level reset, interrupt, or exception handlers load from this object and jump indirectly if the slot is populated.

## Dependencies
It depends on the surrounding ISR library agreeing on the section naming convention `.nds32_jmptbl.NN` and on the symbol name `_nds32_jmptbl_NN`.

## Integration Points
Linker scripts or user objects can override the weak symbol or place data in the section to connect a vector id to a real second-level handler.

## Risks
A zero or missing slot means dispatch falls through to a null entry unless higher-level code guards against it. Because each file looks nearly identical, it is easy to overlook a wrong vector number during maintenance.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
