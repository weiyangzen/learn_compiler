# Research: sources/gcc/libgcc/config/nds32/isr-library/intr_isr_4b.S

## Purpose
This file implements the first-level NDS32 interrupt handler family for the 4-byte vector-size configuration. It exports one of the `_nds32_i_*_4b` entry points selected by save policy and nesting mode.

## Important APIs/Data Structures
The handler is assembled from include fragments "save_mac_regs.inc", "save_fpu_regs.inc", "save_fpu_regs_00.inc", "save_fpu_regs_01.inc", "save_fpu_regs_02.inc", "save_fpu_regs_03.inc", and 11 more. It relies on `_nds32_jmptbl_00` or `_nds32_jmptbl_09` as dispatch bases, plus save/restore macro families and interrupt-level adjustment support.

## Control Flow
The entry path saves context, chooses the second-level handler from the jump table, optionally normalizes the interrupt vector id to a zero-based index, lowers interrupt level via `ADJ_INTR_LVL`, calls the handler, restores the saved state, and returns with `iret`. The 4-byte and non-4-byte variants differ mainly in how the vector id is interpreted and which jump-table base symbol is used.

## Dependencies
It depends on the included save and restore fragments, vector-size configuration macros, and the jump-table section objects that provide one weak handler slot per vector.

## Integration Points
This is the first software layer after a hardware interrupt on NDS32 systems that use the bundled ISR library.

## Risks
Interrupt entry code has a wide configuration matrix and almost no slack for mistakes. Off-by-one vector normalization, wrong save policy, or mismatched nesting assumptions can all produce rare but severe runtime failures.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
