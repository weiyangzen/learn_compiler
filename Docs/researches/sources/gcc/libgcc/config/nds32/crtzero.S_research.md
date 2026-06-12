# Research: sources/gcc/libgcc/config/nds32/crtzero.S

## Purpose
This file is a sample startup implementation for Andes NDS32. It demonstrates how early runtime code can jump into `_start`, initialize frame and global pointers, clear `.bss`, call `main`, and terminate.

## Important APIs/Data Structures
The key symbol is _start, .L_fp_gp_lp_init, .L_stack_init, .L_bss_init, .L_clear_bss, .L_call_main, and 1 more and the code contributes to sections .nds32_init, .text. It relies on linker-defined symbols like `_FP_BASE_`, `_SDA_BASE_`, `_stack`, `_edata`, and `_end`.

## Control Flow
Execution begins in `.nds32_init` with a jump to `_start`. `_start` initializes `fp`, `gp`, `lp`, and the aligned stack pointer, then clears the `.bss` range byte by byte, optionally could prepare argc/argv, and finally calls `main` if present before terminating through a syscall.

## Dependencies
It depends on linker-script symbols, NDS32 register conventions, and a system environment where the termination syscall is meaningful.

## Integration Points
The comments explicitly position this as a reference implementation for newlib or mculib startup code rather than a one-size-fits-all production crt.

## Risks
Because it is a sample, projects may copy it without reviewing whether its linker symbols, stack policy, or syscall numbers match their actual platform. The byte-at-a-time `.bss` clear is also correct but not optimized.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
