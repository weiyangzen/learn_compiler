# Research: sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac-platform.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw-axi-dmac/dw-axi-dmac-platform.c`
- Full platform driver for Synopsys DesignWare AXI DMAC: probes MMIO/IRQs/clocks/resets, parses firmware properties, builds `virt-dma` channels, prepares HW LLIs for memcpy/slave SG/cyclic transfers, and handles runtime PM plus interrupt-driven completion.
- Important symbols include low-level register helpers (`axi_dma_iowrite*`, `axi_chan_iowrite*`), descriptor lifecycle (`axi_desc_alloc/get/put`), transfer preparation (`dw_axi_dma_set_hw_desc`, `dma_chan_prep_dma_memcpy`, `dw_axi_dma_chan_prep_slave_sg`, `dw_axi_dma_chan_prep_cyclic`), and runtime control (`dma_chan_issue_pending`, `dma_chan_pause/resume/terminate_all`, `dw_axi_dma_interrupt`).
- Dependencies: private register/layout constants from `dw-axi-dmac.h`, `virt-dma`, dmaengine core, OF DMA xlate, PM runtime/clocks/resets, and firmware properties like `dma-channels`, `snps,dma-masters`, `snps,data-width`, `snps,block-size`, `snps,priority`, `snps,axi-max-burst-len`.
- Integration role is a provider-facing DMA controller: it registers a `dma_device`, optionally exposes `of_dma_controller_register`, and adapts multiple IP variants through match-data flags (`HAS_APB_REGS`, `HAS_RESETS`, `USE_CFG2`, `ARG0_AS_CHAN`).
- Risks/study notes: descriptor accounting is manual and errors in LLP chaining or `completed_blocks` math directly affect residue/cyclic callbacks; several code paths depend on channel-count-specific register maps and 16+ channel bit packing, so variant-specific regressions are likely there.
