# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_acp_eng_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_acp_eng_regs.h`
Purpose: register map for the queue-manager ARC ACP engine.  
Important symbols/configuration: large banks of `ACP_PI_REG_*`, `ACP_CI_REG_*`, `ACP_PR_REG_*`, and `ACP_MK_REG_*` (0..63 each), followed by selected queue and grant/debug counters.  
Dependencies/integration/risk/study notes: integrates with ARC-side queue/priority control, likely tracking producer/consumer pointers and per-queue metadata. Risk is high operational complexity: the interface is wide and repetitive, so tooling or array-based access is preferable to manual per-register handling.
