# Research: sources/gcc/libgcc/config/nds32/isr-library/reset_4b.S

## Purpose
This file implements the NDS32 4-byte vector-size reset entry sequence as `_nds32_reset_4b`. It handles cold boot, warm boot, and NMI resume decisions before jumping into the configured second-level reset handler.

## Important APIs/Data Structures
It depends on linker or user-provided symbols such as `_SDA_BASE_`, `_FP_BASE_` when applicable, `_stack`, `_nds32_init_mem`, `_nds32_nmih`, `_nds32_wrh`, and `_nds32_jmptbl_00`, plus any included fragments none. The file also manipulates architectural registers like `IVB`, `MSC_CFG`, `FUCOP_CTL`, `ITB`, and `FPCSR`.

## Control Flow
The entry point first checks whether a nonzero stack pointer indicates NMI or warm-boot context, optionally saves the interrupted register set, and tries the user-provided NMI or warm-reset hook. If that path cannot resume, it performs cold-boot setup: programs vector size, initializes global, frame, and stack pointers, optionally enables the FPU and EX9 table base, optionally calls `_nds32_init_mem`, then loads the real reset handler from `_nds32_jmptbl_00` and jumps to it. If that handler ever returns, the code triggers a debug `break` as a fail-stop.

## Dependencies
It depends on NDS32 privilege instructions, optional architectural extensions, and a consistent contract with the jump-table objects and optional user hooks.

## Integration Points
This is the top-level boot handoff for systems using the bundled NDS32 ISR library. Every later startup stage depends on the register initialization and cold-versus-warm boot discrimination done here.

## Risks
Reset code has the highest blast radius in the whole set. Mistakes in stack initialization, vector-size programming, or resume-state restoration can prevent the system from booting or resuming at all.

## Test/Build Signals
The build signal is successful assembly or compilation of the NDS32 runtime objects with the expected configuration macros. Runtime confidence comes from booting or simulating the matching vector-size and nesting configuration and observing correct ISR dispatch, state save/restore, and startup handoff.
