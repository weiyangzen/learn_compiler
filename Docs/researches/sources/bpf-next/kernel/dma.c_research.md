# Research: sources/bpf-next/kernel/dma.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma.c`
- Purpose: legacy global DMA channel allocator for PC/ISA-style DMA channels plus `/proc/dma` reporting.
- Important symbols: `request_dma()` claims a channel with `xchg()` on `dma_chan_busy[].lock`; `free_dma()` releases it; channel 4 is pre-reserved as `"cascade"`; `dma_spin_lock` is exported.
- Dependencies/integration: only compiled meaningfully when `MAX_DMA_CHANNELS` exists in arch headers; `/proc/dma` is added under `CONFIG_PROC_FS`.
- Risks/study notes: extremely small state model (`lock` + `device_id`), no owner verification on free, and mainly relevant as compatibility plumbing rather than modern DMA-mapping infrastructure.
