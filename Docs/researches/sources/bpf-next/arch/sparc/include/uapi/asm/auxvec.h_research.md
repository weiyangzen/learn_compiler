# Research: sources/bpf-next/arch/sparc/include/uapi/asm/auxvec.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/auxvec.h`
Purpose: SPARC-specific ELF auxiliary vector definitions. Important symbols: `AT_SYSINFO_EHDR`, ADI-related keys (`AT_ADI_BLKSZ`, `AT_ADI_NBITS`, `AT_ADI_UEONADI`), and `AT_VECTOR_SIZE_ARCH`. Integration/risk/study: these constants bridge kernel feature exposure to libc/runtime startup, especially for ADI-capable systems.
