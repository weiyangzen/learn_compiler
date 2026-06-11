# Research: sources/bpf-next/drivers/dma/xilinx/xdma-regs.h

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/xilinx/xdma-regs.h`
Register and descriptor ABI header for AMD/Xilinx XDMA PCIe DMA hardware.

- Purpose: defines host-visible register space, channel offsets, interrupt registers, and on-host descriptor format consumed by `xdma.c`.
- Important symbols/configuration: `XDMA_MAX_CHANNELS`, descriptor geometry (`XDMA_DESC_ADJACENT`, `XDMA_DESC_BLOCK_NUM`, `XDMA_DESC_BLEN_MAX`, `struct xdma_hw_desc`), channel control/status bits, SGDMA descriptor-pointer registers, and IRQ vector-table registers.
- Descriptor ABI: each hardware descriptor stores `control`, `bytes`, `src_addr`, `dst_addr`, `next_desc`; the control word encodes a magic constant, adjacent-descriptor count, and flags such as `STOPPED`/`COMPLETED`.
- Integration role: `xdma.c` uses these definitions to build descriptor blocks, validate available channels via `XDMA_CHAN_CHECK_TARGET()`, and drive channel/IRQ MMIO through regmap.
- Risks: descriptor control layout is hardware ABI and little-endian specific; several constants encode batching behavior, so arithmetic mistakes in adjacent-count handling can break chained transfers.
- Study notes: read alongside `xdma_alloc_desc()`, `xdma_link_*_desc_blocks()`, and ISR resume logic in `xdma.c`.
