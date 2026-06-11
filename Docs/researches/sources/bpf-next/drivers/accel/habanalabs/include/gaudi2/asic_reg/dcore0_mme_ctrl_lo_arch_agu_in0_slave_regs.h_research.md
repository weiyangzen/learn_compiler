# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in0_slave_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in0_slave_regs.h`
Purpose: slave-side `IN0` AGU register addresses.  
Important symbols/configuration: `mmDCORE0_MME_CTRL_LO_ARCH_AGU_IN0_SLAVE_ROI_BASE_OFFSET_0..4` at `0x40CB170..0x40CB180`.  
Dependencies/integration/risk/study notes: integrates with slave tensor fetch addressing. Risk is confusion with the master block because the register pattern is identical except for base address and symbol suffix.
