# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_0_regs.h`
Register offsets for DMA queue manager 0. It maps the global QMAN controls, producer/completion queues, CP message bases, LDMA offset programming for the CP, fence tracking, and buffer inspection registers.

The block is rooted at `0x400000`, matching `mmDMA_QM_0_BASE` in `goya_blocks.h`. Important groups are `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, and debug buffer windows `PQ_BUF_*` / `CQ_BUF_*`. Integration is direct: `goya_regs.h` includes it, and `goya_masks.h` defines several high-level enable/stop/error masks specifically using QM0 bit positions. Risks: because higher-level macros key off QM0 field names, it implicitly serves as the canonical layout for other DMA QMs; any divergence across engines would be hazardous, though not shown here. Study note: use this as the reference layout when reading QM1-4, which appear as rebased clones.
