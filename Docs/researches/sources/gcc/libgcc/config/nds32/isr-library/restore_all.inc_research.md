# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_all.inc

## Purpose
This include fragment defines the `RESTORE_ALL` macro for NDS32 ISR code. It restores full interrupt context after a handler that saved every register.

## Important APIs/Data Structures
The key API is the `RESTORE_ALL` assembler macro, which composes lower-level helpers such as RESTORE_ALL. It restores IPC and IPSW first, then any FPU, MAC, user, and finally general registers.

## Control Flow
The macro is straight-line restore logic. It reenables interrupts with `setgie.d`, performs a data-synchronization barrier, pops saved special-register values, reinstalls optional extension state, and reloads either the reduced or full general register set from the stack.

## Dependencies
It depends on companion include fragments providing `RESTORE_FPU_REGS`, `RESTORE_MAC_REGS`, and `RESTORE_USR_REGS`, plus the exact stack layout established by the matching save macro.

## Integration Points
First-level exception and interrupt handlers expand this macro just before `iret` when they used the all-register save path.

## Risks
Save and restore macros must remain perfectly symmetric. Any stack-layout drift or extension-state mismatch will corrupt the return context in ways that are hard to debug.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
