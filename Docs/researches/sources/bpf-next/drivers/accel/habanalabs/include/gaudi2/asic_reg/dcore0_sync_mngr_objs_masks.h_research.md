# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_objs_masks.h`
Purpose: bitfield definitions for sync objects and monitors (`SOB_OBJS`).  
Important symbols/configuration: SOB object value/inc/long-SOB/trace-evict bits, monitor payload address/data, monitor arm/config/status fields, and global security/privacy vectors.  
Dependencies/integration/risk/study notes: integrates conceptually with the sync-manager global CQ configuration, since monitors can drive CQ/LBW actions. Main risk is semantic complexity: monitor arm/config fields combine SID selection, masks, long-SOB handling, write count, and CQ/LBW enable flags in compact words.
