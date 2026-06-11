# Research: sources/bpf-next/include/linux/platform_data/dma-dw.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dma-dw.h`
- Platform-data header for Synopsys DesignWare DMA controllers and slave endpoints.
- Important symbols: hardware limits (`DW_DMA_MAX_NR_*`, burst bounds), `struct dw_dma_slave` for per-client routing/handshake polarity, and `struct dw_dma_platform_data` for controller-wide topology, channel order/priority, widths, burst sizes, `protctl`, and quirks.
- Dependencies: `bits.h`, `types.h`, forward-declared `struct device`.
- Integration role: older platform-instantiated DW-DMA users pass this data to describe non-discoverable hardware capabilities and per-slave DMA request lines.
- Risks/study notes: many fields are “raw hardware capability” numbers, so bad values can break transfer programming without type safety. `data_width[]`, `multi_block[]`, and `max_burst[]` are fixed-size arrays keyed by master/channel count and must match `nr_*`.
