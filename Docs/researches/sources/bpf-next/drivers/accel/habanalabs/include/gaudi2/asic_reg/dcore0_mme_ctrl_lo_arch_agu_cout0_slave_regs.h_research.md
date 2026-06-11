# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout0_slave_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout0_slave_regs.h`
Purpose: slave-side counterpart of the `COUT0` AGU register block, again exposing five ROI base-offset registers.  
Important symbols/configuration: `mmDCORE0_MME_CTRL_LO_ARCH_AGU_COUT0_SLAVE_ROI_BASE_OFFSET_0..4` at `0x40CB240..0x40CB250`.  
Dependencies/integration/risk/study notes: integrates with master/slave MME execution flows where slave ROI addressing differs from master. Risk is pairing master/slave tables incorrectly since the shape is identical and only the symbol names/addresses differ.
