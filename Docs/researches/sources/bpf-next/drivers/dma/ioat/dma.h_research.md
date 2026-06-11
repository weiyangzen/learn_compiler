# Research: sources/bpf-next/drivers/dma/ioat/dma.h

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/dma.h`
- Purpose: shared driver contract for I/OAT, defining device/channel/ring structures, state bits, inline MMIO helpers, ring accounting, and exported operation prototypes.
- Important symbols/configuration: `struct ioatdma_device`, `struct ioatdma_chan`, `struct ioat_ring_ent`, `struct ioat_sed_ent`; state bits like `IOAT_CHAN_DOWN`, `IOAT_RUN`, `IOAT_CHAN_ACTIVE`; ring helpers `ioat_ring_active/pending/space`; source-count conversion macros and `NULL_DESC_BUFFER_SIZE`.
- Dependencies/integration/risk/study notes: binds together `hw.h` descriptor layouts and `registers.h` offsets, and exposes prep/init/sysfs entrypoints; integration relies on correct lock discipline around `prep_lock`/`cleanup_lock`; study the ring invariants first, especially that one descriptor is intentionally kept free for resize safety.
