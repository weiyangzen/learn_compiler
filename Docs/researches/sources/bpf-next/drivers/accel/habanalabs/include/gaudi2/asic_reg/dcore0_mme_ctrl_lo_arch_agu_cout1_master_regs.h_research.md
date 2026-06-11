# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout1_master_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout1_master_regs.h`
Purpose: register definitions for master-side output AGU channel `COUT1`.  
Important symbols/configuration: `ROI_BASE_OFFSET_0..4` at `0x40CB254..0x40CB264`, continuing the contiguous AGU descriptor region.  
Dependencies/integration/risk/study notes: same integration pattern as `COUT0`, but for the second output channel. Study it together with `COUT1` slave/master files to confirm channel numbering and address sequencing.
