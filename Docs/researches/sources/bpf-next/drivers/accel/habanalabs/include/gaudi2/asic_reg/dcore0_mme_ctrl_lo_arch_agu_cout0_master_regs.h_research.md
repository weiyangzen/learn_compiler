# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout0_master_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout0_master_regs.h`
Purpose: auto-generated register address map for `DCORE0_MME_CTRL_LO_ARCH_AGU_COUT0_MASTER`, exposing five `ROI_BASE_OFFSET_n` words for the master-side output AGU lane 0.  
Important symbols/configuration: `mmDCORE0_MME_CTRL_LO_ARCH_AGU_COUT0_MASTER_ROI_BASE_OFFSET_0..4` at `0x40CB22C..0x40CB23C`, tightly packed on 4-byte boundaries.  
Dependencies/integration/risk/study notes: consumed by low-level driver code that programs MME AGU output ROI offsets; depends only on the shared naming convention and the hardware spec behind `MME_AGU_CORE`. Main risk is misusing these raw offsets as semantic fields without consulting the corresponding descriptor layout.
