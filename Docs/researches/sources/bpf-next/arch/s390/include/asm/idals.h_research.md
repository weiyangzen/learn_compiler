# Research: sources/bpf-next/arch/s390/include/asm/idals.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/idals.h`
Core IDAL helper library for channel I/O DMA addressing. It computes when IDALs are needed (`idal_is_needed()` crossing 2GB), counts 4K/2K words, builds IDAW arrays, normalizes CCW CDAs with optional IDA allocation, and provides `idal_buffer` alloc/free/copy helpers plus null-terminated arrays sized to `CCW_MAX_BYTE_COUNT`. Integration is with `struct ccw1`, DMA address conversion helpers, page allocation, and usercopy; biggest risks are ownership/lifetime of allocated IDAL memory, error unwinding in multi-chunk allocations, and the 31-bit/2GB assumptions embedded in direct-vs-IDAL addressing.
