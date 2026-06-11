# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_4_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/dma_qm_4_regs.h`
Register map for DMA queue manager 4 at base `0x420000`, structurally identical to QM0-3. It provides the final DMA QMAN instance in this subset.

Important groups remain `GLBL_*`, `PQ_*`, `CQ_*`, and `CP_*`; the address range ends with queue buffer inspection registers at `0x42030C`. Integration role is as the companion QMAN for DMA channel 4, reflected in `goya_blocks.h`. Risks: as with the other cloned QMAN headers, the absence of per-instance mask files in this subset implies field reuse assumptions elsewhere. Study note: channels/QMs 0-4 form a consistent replicated hardware cluster in the memory map.
