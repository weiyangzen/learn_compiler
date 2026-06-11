# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_glbl_regs.h`
Purpose: full register-address map for the sync-manager global block.  
Important symbols/configuration: top-level SEI/protection registers plus large indexed banks for 64 CQ base-address low/high registers, size-log2, PI, security, LBW address/data, and CQ increment mode.  
Dependencies/integration/risk/study notes: this is the core address map for programming sync-object completion queues and local bus writeback behavior. Study it with the masks header and the `objs_masks.h` file to connect global queue setup with per-object/monitor behavior.
