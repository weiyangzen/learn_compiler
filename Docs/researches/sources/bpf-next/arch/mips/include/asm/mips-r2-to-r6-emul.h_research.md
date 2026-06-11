# Research: sources/bpf-next/arch/mips/include/asm/mips-r2-to-r6-emul.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-r2-to-r6-emul.h`
Purpose: interface and stats definitions for the MIPS R2-on-R6 instruction emulator. Important symbols are the per-CPU/debugfs stats structs, `MIPS_R2_STATS`/`MIPS_R2BR_STATS` macros, decoder table struct, `do_trap_or_bp()` declaration, the `mipsr2_emulation` toggle, `mipsr2_decoder()`, and `NO_R6EMU`; dependencies include `struct pt_regs`, `__get_user`, preemption control, and debugfs config. Integration is exception-path instruction emulation on R6 cores; risks are trap-path cost, conditional stats side effects, and the stubbed-out no-op decoder when the emulator is disabled.
