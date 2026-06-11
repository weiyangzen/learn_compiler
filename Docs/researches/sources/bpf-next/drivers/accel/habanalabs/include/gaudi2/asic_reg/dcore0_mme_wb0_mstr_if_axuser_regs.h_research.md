# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_wb0_mstr_if_axuser_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_wb0_mstr_if_axuser_regs.h`
Purpose: AXUSER register map for the `WB0` master interface.  
Important symbols/configuration: the same standard HB/LB attribute registers, at `0x40F9A80..0x40F9ACC`.  
Dependencies/integration/risk/study notes: used to tune writeback-side transactions. Risk is global consistency: different engines exposing the same knobs can drift if software configures them independently.
