# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/Kconfig

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/Kconfig`
- Purpose: Kconfig for the HVA encoder driver and optional debugfs support.
- Important symbols: `VIDEO_STI_HVA`, `VIDEO_STI_HVA_DEBUGFS`.
- Dependencies: V4L mem2mem, `VIDEO_DEV`, STI arch or `COMPILE_TEST`; selects VB2 DMA-contig and V4L2 M2M.
- Integration role: build-time enablement for the encoder module and its debug instrumentation.
- Risks: debugfs option exposes internal state and register dumps; suitable for diagnostics, not production by default.
- Study notes: unlike DELTA, HVA is a single visible config symbol plus optional debugfs.
