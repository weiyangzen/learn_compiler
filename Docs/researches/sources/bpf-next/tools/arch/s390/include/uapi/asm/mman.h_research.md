# Research: sources/bpf-next/tools/arch/s390/include/uapi/asm/mman.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/mman.h`
- Purpose: s390 mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman and defines missing `MAP_32BIT` as `0`.
- Integration/risk/study notes: simple portability header.
