# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.h`
- Purpose: public interface for the Xilinx DMA/video-node layer.
- Important symbols: `struct xvip_pipeline` (media pipeline, lock, use/stream counts, output DMA), `struct xvip_dma` (video node, pad, format state, vb2 queue, DMA channel, interleaved template), `to_xvip_pipeline()`, `to_xvip_dma()`, and init/cleanup prototypes.
- Integration/risk/study notes: this header is the contract between composite graph management (`xilinx-vipp.c`) and DMA execution (`xilinx-dma.c`); callers rely on embedded ownership and lock layout, so ABI changes here ripple widely.
