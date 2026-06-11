# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_blocks.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_blocks.h`
Top-level block memory map for the Goya ASIC. It defines absolute base addresses, max offsets, and section sizes for a very large set of hardware units: DMA, MME, TPC, SRAM router tiles, PCIe, CPU, PSOC, PLLs, monitoring/debug blocks, and trace infrastructure.

Important symbols here are the `mm<block>_BASE`, `<BLOCK>_MAX_OFFSET`, and `<BLOCK>_SECTION` triplets. For this subset, the most relevant entries are `mmDMA_QM_[0-4]_BASE`, `mmDMA_CH_[0-4]_BASE`, `mmDMA_NRTR_BASE`, `mmDMA_MACRO_BASE`, `mmIC_PLL_BASE`, `mmMC_PLL_BASE`, and `mmMME1_RTR_BASE`. Dependencies are none beyond consumers including it; `goya_regs.h` includes this file first to ground all relative register offsets. Risks: this is hardware ABI and address-space contract, so even formatting-only edits can be dangerous if tooling parses it; `MAX_OFFSET` and `SECTION` are distinct and must not be conflated. Study note: this file is the quickest way to understand Goya’s physical MMIO topology and replicated engine tiling.
