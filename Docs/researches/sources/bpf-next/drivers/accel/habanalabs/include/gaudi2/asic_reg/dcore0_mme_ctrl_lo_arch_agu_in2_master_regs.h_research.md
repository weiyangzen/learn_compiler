# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in2_master_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_in2_master_regs.h`
Purpose: master-side AGU input channel `IN2` register definitions.  
Important symbols/configuration: `ROI_BASE_OFFSET_0..4` at `0x40CB1AC..0x40CB1BC`.  
Dependencies/integration/risk/study notes: integrates with whichever tensor/input slot the hardware labels as `IN2`. Risk remains pure address misuse; there are no masks or semantic comments here.
