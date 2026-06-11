# Research: sources/bpf-next/arch/microblaze/kernel/kgdb.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/kgdb.c`
MicroBlaze KGDB register marshalling and exception entry logic. It maps `pt_regs` to GDB register slots, handles `microblaze_kgdb_break()`, supports continue-with-address, seeds PVR state, and defines `arch_kgdb_ops.gdb_bpt_instr`; integration is with `_debug_exception` in assembly and PVR helpers. The main ABI risk is the hardcoded register numbering/layout and the fact that some special registers are exposed read-only or only partially.
