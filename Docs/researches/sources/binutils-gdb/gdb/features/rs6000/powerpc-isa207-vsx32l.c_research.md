# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx32l.c`
Generated 32-bit Linux ISA 2.07 non-HTM description; it extends the ISA205 VSX stack with `ppr`, `dscr`, `tar`, `ebb`, and Linux PMU registers, but stops short of checkpointed HTM banks. Important details are new control/perf regs 139-149 and auxiliary regs marked with flag `0` in the EBB/PMU features. Integration role is a modern but non-transactional PPC Linux layout; risk is easy confusion with the HTM variant because the prefixes only diverge late in the file.
