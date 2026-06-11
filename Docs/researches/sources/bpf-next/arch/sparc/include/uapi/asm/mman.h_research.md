# Research: sources/bpf-next/arch/sparc/include/uapi/asm/mman.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/mman.h`
Purpose: SPARC mmap/mprotect UAPI additions over `mman-common.h`. Important symbols: `PROT_ADI`, SunOS-style map flags, and `MCL_*` values including `MCL_ONFAULT`. Integration/risk/study: `PROT_ADI` is the key arch-specific feature here; the rest are ABI flags with SunOS naming/history.
