# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_regs.h`
Register offsets for the `MME1_RTR` block. It defines MMIO locations for HBW/LBW arbitration registers across read/write request/response paths, per-direction max credits, debug arbitration state, split coefficient tables, range hit/mask/base tables, regulator controls/results, and scrambling.

The address space starts at `0x40100` relative to the MME1 router block, and the repeated table structure closely mirrors the DMA router layout. Integration is visible via `goya_blocks.h` (`mmMME1_RTR_BASE`) and `goya_regs.h`. Risks: the block has many similarly named arrays with different semantic roles; software must preserve the distinction between absolute block base from `goya_blocks.h` and these relative register offsets. Study note: this file plus `mme1_rtr_masks.h` provide a full low-level map of one MME router instance and are a good template for understanding other router blocks not shown here.
