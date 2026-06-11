# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-queue.h`
- Purpose: queue/DMA inline helpers and queue/stream API declarations.
- Important symbols: `ivtv_use_pio`, `ivtv_use_dma`, sync helpers for buffer and SG memory, `IVTV_DMA_UNMAPPED`, `SLICED_VBI_PIO`.
- Dependencies: DMA direction and stream type fields supplied by stream setup.
- Integration role: centralizes policy for whether a stream uses PIO or DMA and how mapped buffers are synced.
- Risks: `SLICED_VBI_PIO` is compile-time hardcoded to `0`, so behavior changes require source edits rather than runtime configuration.
- Study notes: these inlines are referenced frequently in IRQ and stream code and explain why some streams are always PIO.
