# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in0_master_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in0_master_regs.h`
Purpose: address table for master-side input AGU channel `IN0`.  
Important symbols/configuration: five `ROI_BASE_OFFSET_n` defines at `0x40CB15C..0x40CB16C`.  
Dependencies/integration/risk/study notes: likely used when programming tensor/input windowing for one input stream. Good study anchor for how AGU input channels are laid out before the output AGU blocks.
