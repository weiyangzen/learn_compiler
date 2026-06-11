# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_qm_regs.h

Source group: `group-000989-cf41cb4efd4c`
Grouped report: `Docs/researches/groups/group-000989-cf41cb4efd4c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_qm_regs.h`
- Purpose: auto-generated MMIO register map for Gaudi `DMA7_QM`, labeled as `QMAN`; this is a pure address-definition header with no logic.
- Important symbols/configuration: registers are grouped by subsystem: `GLBL_*` for global config/status/protection/error state, `PQ_*` for producer queues, `CQ_*` for completion queues, `CP_*` for command processor/message/fence/barrier state, `ARB_*` for arbitration/credits/weights, then `CGM_*`, local range, indirect APB gateway, and global error address/data registers.
- Dependencies: consumers need a separate MMIO access layer and, in practice, matching bitfield/mask definitions from other headers; this file only supplies register offsets.
- Integration role: central hardware ABI for programming DMA7 queue management, including queue ring setup, completion handling, command processor messaging/fences, and arbitration tuning.
- Risks: very high typo/wrong-register risk because many symbols differ only by suffix/index; some names suggest hardware spelling is preserved verbatim (`CHOISE`), so “fixing” names elsewhere would break mapping; misuse of `_LO/_HI`, `_STS`, or per-queue indices can silently target the wrong hardware lane.
- Study notes: the layout is strongly block-structured. Read it as `global -> PQ -> CQ -> CP -> arbitration -> misc`. Queue families are mostly repeated over indices `0..3` or `0..4`, while arbiter credits expand to `0..31`.
