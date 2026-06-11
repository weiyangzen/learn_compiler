# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.h`
- Purpose: declarations for DELTA DMA helpers.
- Important symbols: prototypes for `hw_alloc()` and `hw_free()`.
- Dependencies: expects `struct delta_ctx` and `struct delta_buf`.
- Integration role: included by IPC and codec code that need hardware-visible memory.
- Risks: none in the header itself.
- Study notes: very small abstraction layer; buffer metadata actually lives in `delta.h`.
