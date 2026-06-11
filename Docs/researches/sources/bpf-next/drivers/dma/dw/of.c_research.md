# Research: sources/bpf-next/drivers/dma/dw/of.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/of.c`
- Device-tree parsing and OF DMA-controller registration for the DW AHB DMAC family.
- Key functions are `dw_dma_parse_dt()` for platform-data synthesis and `dw_dma_of_xlate()` for converting phandle args into `struct dw_dma_slave` plus a requested slave channel.
- Dependencies: OF core, OF DMA helpers, `internal.h`, and `dw_dma_filter()` from the generic engine.
- Integration role: lets platform probe remain generic while still accepting DT-specific master/channel/burst/protection settings.
- Risks/study notes: DT argument validation is strict and uses controller limits; parsing supports both deprecated `data_width` and newer `data-width`, so device-tree compatibility behavior matters here.
