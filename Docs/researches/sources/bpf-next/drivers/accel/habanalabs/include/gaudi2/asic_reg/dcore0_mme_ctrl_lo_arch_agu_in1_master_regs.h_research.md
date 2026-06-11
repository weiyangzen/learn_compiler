# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in1_master_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in1_master_regs.h`
Purpose: master-side register map for AGU input channel `IN1`.  
Important symbols/configuration: five ROI base-offset registers at `0x40CB184..0x40CB194`.  
Dependencies/integration/risk/study notes: part of the repeated AGU input-channel family. The repeating pattern suggests code generation and favors table-driven software over hardcoded per-channel logic.
