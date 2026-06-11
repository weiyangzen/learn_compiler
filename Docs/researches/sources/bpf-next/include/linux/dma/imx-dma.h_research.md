# Research: sources/bpf-next/include/linux/dma/imx-dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/imx-dma.h`
Purpose: i.MX DMA client-facing definitions, mostly for SDMA peripheral typing and per-channel configuration.

Important symbols: `enum sdma_peripheral_type`, `enum imx_dma_prio`, `struct imx_dma_data`, helpers `imx_dma_is_ipu()` / `imx_dma_is_general_purpose()`, and `struct sdma_peripheral_config` for multi-FIFO audio/peripheral layouts. Dependencies include DMAEngine, scatterlists, devices, and string-based device/driver names.

Integration role: client drivers describe request lines, peripheral type, priority, and special FIFO layouts to the i.MX DMA engine. Risks: the helper predicates rely on string comparisons against device or driver names, which is brittle; audio FIFO config also packs hardware assumptions into integer fields with no validation here.

Study notes: `sdma_peripheral_config` comments are especially useful because they explain the multichannel FIFO traversal model.
