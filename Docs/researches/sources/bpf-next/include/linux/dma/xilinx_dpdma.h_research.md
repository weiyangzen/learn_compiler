# Research: sources/bpf-next/include/linux/dma/xilinx_dpdma.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dma/xilinx_dpdma.h`
Minimal per-peripheral config header for Xilinx DPDMA exposing `struct xilinx_dpdma_peripheral_config` with a single `video_group` flag. It only depends on basic kernel types and is intended to be passed through generic DMA slave configuration’s `peripheral_config` hook. Integration role is narrow: an out-of-band capability/config selector for DPDMA clients. Risk/study note: semantics are intentionally sparse; behavior must be read from the driver using this struct.
