# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_cgm_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_cgm_regs.h`
Purpose: minimal register map for queue-manager congestion/global management (`QMAN_CGM`).  
Important symbols/configuration: only `CFG`, `STS`, and `CFG1`.  
Dependencies/integration/risk/study notes: likely a compact tuning/status island referenced by queue-manager control code. Risk is under-documentation: the names imply important policy behavior, but no masks are present here.
