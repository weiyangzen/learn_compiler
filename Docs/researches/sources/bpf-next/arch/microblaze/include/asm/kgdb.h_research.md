# Research: sources/bpf-next/arch/microblaze/include/asm/kgdb.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/kgdb.h`
Purpose: KGDB architecture support constants and breakpoint helper. It defines `NUMREGBYTES`, `BREAK_INSTR_SIZE`, `CACHE_FLUSH_IS_SAFE`, inline `arch_kgdb_breakpoint()` using `brki r16, 0x18`, and prototype `microblaze_kgdb_break()`.
