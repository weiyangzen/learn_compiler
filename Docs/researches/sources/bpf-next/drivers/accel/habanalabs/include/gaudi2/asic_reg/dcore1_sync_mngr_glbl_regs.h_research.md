# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_sync_mngr_glbl_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore1_sync_mngr_glbl_regs.h`
- Purpose: global sync-manager register map for DCORE1, centered on SOB/CQ/LBW coordination.
- Important symbols: SEI mask/cause, L2H compare/mask, ASID/security knobs, PI sizing, `CQ_BASE_ADDR_{L,H}_0..63`, `CQ_SIZE_LOG2_0..63`, `CQ_PI_0..63`, `CQ_SEC_0..63`, `LBW_ADDR_{L,H}_0..63`, `LBW_DATA_0..63`, and `CQ_INC_MODE_0..63`.
- Dependencies/integration: this block appears to provision many completion queues and low-bandwidth writeback channels for synchronization/completion signaling across the dcore.
- Risks/study notes: the repeated 64-entry arrays dominate the interface and strongly suggest table-driven software; split addresses and per-queue security/increment modes make off-by-one or slot-mismatch bugs likely.
