# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_regs.h`
Purpose: MMIO address map for the sync-manager master-interface AXUSER block.  
Important symbols/configuration: standard AXUSER register family at `0x411FA80..0x411FACC`.  
Dependencies/integration/risk/study notes: operationally depends on the mask header for actual field construction. This pair is a good template for understanding the repeated AXUSER programming model used across Gaudi2 blocks.
