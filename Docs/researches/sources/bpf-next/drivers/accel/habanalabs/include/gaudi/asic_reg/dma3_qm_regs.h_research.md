# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_qm_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma3_qm_regs.h`
- Purpose: queue-manager register definitions for `DMA3_QM` at base `0x568000`.
- Important symbols/configuration: same `QMAN` template: `GLBL_*`, indexed `PQ_*` and `CQ_*`, `CP_*` for command processing/fences/barriers, `ARB_*` for credits/weights/quiet period/message routing, then `CGM_*`, local range, APB gateway, and global error/mem-init status.
- Dependencies: only include guard and macro definitions; requires external field definitions and queue-management code.
- Integration role: fixes the DMA3 queue-manager hardware ABI, likely used by driver paths that enqueue work and drain completion/fence state for DMA3.
- Risks: repeated macro families are easy to misuse programmatically if code constructs indices manually; auto-generated nature means local fixes should happen in the generator, not here.
- Study notes: the presence of 4 producer queues, 5 completion queues, and 32 arb master credit/status slots is worth retaining when reasoning about fan-out and scheduling capacity.
