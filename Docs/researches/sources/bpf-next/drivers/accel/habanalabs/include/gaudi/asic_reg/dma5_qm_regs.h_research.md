# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma5_qm_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma5_qm_regs.h`
- Purpose: queue-manager register offsets for `DMA5_QM` at base `0x5A8000`.
- Important symbols/configuration: same QMAN layout as earlier instances: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, `CGM_*`, range/APB gateway, and global error/memory-init state.
- Dependencies: none beyond preprocessing; all higher-level semantics are external.
- Integration role: exposes DMA5 submission/completion/control-plane register addresses to the driver, complementing the separate DMA5 core execution block.
- Risks: because these headers are generated and largely identical except base address, diff review can miss incorrect regenerations or mismatched include usage; the macros themselves provide no bounds checking on queue indices.
- Study notes: `CP_MSG_BASE*`, `CP_FENCE*`, and `CQ_*` are the most likely touchpoints for software-visible synchronization and completion paths.
