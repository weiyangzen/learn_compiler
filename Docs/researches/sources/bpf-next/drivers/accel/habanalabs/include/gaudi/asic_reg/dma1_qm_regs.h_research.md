# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_qm_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma1_qm_regs.h`
- Purpose: auto-generated MMIO register map for Gaudi `DMA1_QM` (`QMAN`) at base `0x528000`; this is a hardware-address catalogue, not executable logic.
- Important symbols/configuration: macros are grouped by subsystem: `GLBL_*` for queue-manager global config/status/security, `PQ_*` for four producer queues, `CQ_*` for five completion queues, `CP_*` for command-processor message/fence/barrier state, `ARB_*` for arbitration/credit scheduling, plus `CGM_*`, local-range, indirect APB gateway, and global error registers.
- Dependencies: pure preprocessor header with only a guard; real users must come from driver code that performs MMIO reads/writes and separately knows field encodings and programming order.
- Integration role: defines the ABI-like contract between Gaudi queue-manager driver code and DMA1 queue-manager hardware; offsets here must line up exactly with silicon/firmware expectations.
- Risks: this file is explicitly auto-generated, so hand edits would be overwritten; the large repeated register families make copy/paste or wrong-index usage easy; confusing `DMA1_QM` addresses with another engine’s `QM` header would silently target the wrong MMIO window.
- Study notes: treat it as a layout map. The most useful mental model is `GLBL -> PQ -> CQ -> CP -> ARB -> misc/error`, with indexed queue resources showing the hardware fan-out.
