# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout1_slave_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout1_slave_regs.h`
Purpose: slave-side register map for output AGU channel `COUT1`.  
Important symbols/configuration: `mmDCORE0_MME_CTRL_LO_ARCH_AGU_COUT1_SLAVE_ROI_BASE_OFFSET_0..4` at `0x40CB268..0x40CB278`.  
Dependencies/integration/risk/study notes: intended for descriptor programming on the slave execution path. Risk is silent misaddressing because all five registers are plain constants with no type/field metadata.
