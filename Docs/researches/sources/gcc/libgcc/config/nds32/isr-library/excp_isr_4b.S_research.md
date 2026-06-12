# Research: sources/gcc/libgcc/config/nds32/isr-library/excp_isr_4b.S

## Purpose
This file implements the first-level NDS32 exception handler family for the 4-byte vector-size configuration. It exports one of the `_nds32_e_*_4b` entry points depending on whether the build saves all registers and whether nested exceptions are allowed.

## Important APIs/Data Structures
The source is built from include fragments "save_mac_regs.inc", "save_fpu_regs.inc", "save_fpu_regs_00.inc", "save_fpu_regs_01.inc", "save_fpu_regs_02.inc", "save_fpu_regs_03.inc", and 11 more. The important data interfaces are the save/restore macros, the `_nds32_jmptbl_00` second-level dispatch table, and the naming convention that encodes save policy and nesting mode in the exported symbol.

## Control Flow
The handler saves either the full machine context or just the partial caller-saved subset, looks up the second-level exception handler through `_nds32_jmptbl_00`, adjusts the interrupt level through `ADJ_INTR_LVL`, calls the target handler with `jral`, restores state, and exits with `iret`. In the 4-byte variant the vector id arrives through the library-managed convention; in the 16-byte variant it is prepared by the vector section generated elsewhere.

## Dependencies
It depends heavily on the save and restore include fragments, vector-size macros, and the link-provided jump-table symbol.

## Integration Points
This is the handoff from hardware exception entry to software exception dispatch for NDS32 bare-metal or RTOS-style environments.

## Risks
Context-save code is brittle because every configuration bit changes the live register set. Any mismatch between save and restore macros, or between vector-id conventions and jump-table lookup, leads to corrupted return state or wrong dispatch.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
