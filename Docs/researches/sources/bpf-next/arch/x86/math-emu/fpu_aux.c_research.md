# Research: sources/bpf-next/arch/x86/math-emu/fpu_aux.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_aux.c`
- Purpose: Implements assorted non-arithmetic x87 instructions: init/clear state, exchange/move, conditional moves, frees, and stack store/load helpers.
- Important symbols: `fpstate_init_soft()`, `finit()`, `finit_()`, `fstsw_()`, `fld_i_()`, `fxch_i()`, `fcmov*()`, `ffree_()`, `ffreep()`, `fst_i_()`, `fstp_i()`.
- Dependencies/integration: Uses emulator state macros, tag helpers, and current task FPU storage.
- Risks/study notes: `fld_i_()` and `fxch_i()` contain much of the visible stack/tag fault behavior. `fpstate_init_soft()` is also part of save/restore integration, not just instruction emulation.
