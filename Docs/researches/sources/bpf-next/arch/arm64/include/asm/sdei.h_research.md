# Research: sources/bpf-next/arch/arm64/include/asm/sdei.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/sdei.h`
Purpose: Software Delegated Exception Interface entry definitions. It declares per-CPU active-event pointers, firmware entry trampolines, handler abort/dispatch routines, and entry-point selection by conduit (`HVC`/`SMC`). Integration: used by SDEI firmware callback paths; risk is that handler state spans assembly, pt_regs setup, and per-CPU event bookkeeping.
