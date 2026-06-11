# Research: sources/bpf-next/arch/sparc/include/uapi/asm/stat.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/stat.h`
Purpose: SPARC `stat`/`stat64` structure definitions for 32-bit and 64-bit ABIs. Important symbols: both struct layouts and `STAT_HAVE_NSEC` on 32-bit. Integration/risk/study: exact field ordering and width differences are compatibility-critical, especially around timestamps and device/inode sizes.
