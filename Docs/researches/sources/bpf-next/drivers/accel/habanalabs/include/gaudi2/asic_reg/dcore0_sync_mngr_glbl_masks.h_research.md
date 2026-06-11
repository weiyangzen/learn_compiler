# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_masks.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_masks.h`
Purpose: bitfield definitions for the sync-manager global (`SOB_GLBL`) registers.  
Important symbols/configuration: covers SEI mask/cause, host interrupt compare/mask, ASID security classes, LBW delay, PI sizing, SOB-only mode, CQ interrupt routing, CQ base/size/PI/security fields, LBW address/data, and CQ increment mode.  
Dependencies/integration/risk/study notes: must be paired with `dcore0_sync_mngr_glbl_regs.h` to access the 64-entry CQ/LBW arrays safely. Risk centers on synchronization bugs: these registers define completion queue behavior and security tagging, so field mistakes can break signaling or isolation.
