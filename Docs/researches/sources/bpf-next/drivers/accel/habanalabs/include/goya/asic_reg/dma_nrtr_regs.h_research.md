# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_regs.h`
MMIO offsets for the DMA interconnect/router block. It defines groups for max-credit registers, arbitration/debug views, split coefficient tables `0..9`, split read/write limit controls, HBW/LBW address-range tables, regulator controls/results, and scrambling controls.

The base window starts at `0x1C0100`; notable multi-entry tables are `SPLIT_COEF_*`, HBW range arrays `0..7`, and LBW range arrays `0..15`. Integration role is clear from `goya_blocks.h` (`mmDMA_NRTR_BASE`) and `goya_regs.h`. Risks: the router exposes many repeated tables with distinct cardinalities (8 HBW vs 16 LBW), so array bounds matter; some timeouts are split into `_0/_1` registers without explanation in this subset. Study note: pair with `dma_nrtr_masks.h` and compare naming with `mme1_rtr_*` to spot shared router design patterns.
