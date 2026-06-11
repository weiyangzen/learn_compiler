# Research: sources/binutils-gdb/gdb/arch/arm-linux.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm-linux.c`
- Purpose: ARM GNU/Linux-specific helpers for signal-frame PC recovery and next-PC fixups for unreadable high-page kernel helper trampolines.
- Important symbols: `arm_linux_sigreturn_next_pc_offset`, `arm_linux_get_next_pcs_fixup`.
- Dependencies/integration: uses stack-layout constants from `arm-linux.h`, ARM decoding helpers/macros from `arm.h`, and plugs into `arm_get_next_pcs_ops::fixup`.
- Risks: signal-frame layout detection is partly heuristic and version-sensitive; high-page helper handling assumes helper calls behave like functions returning via LR.
- Study notes: this is a Linux-specific patch layer on top of the generic ARM stepping engine.
