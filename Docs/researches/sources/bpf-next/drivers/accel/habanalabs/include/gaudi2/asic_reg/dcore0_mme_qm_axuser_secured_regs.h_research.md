# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_axuser_secured_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_axuser_secured_regs.h`
Purpose: secured AXUSER configuration block for the queue manager.  
Important symbols/configuration: same attribute set as the non-secured version, located at `0x40CAB00..0x40CAB4C`.  
Dependencies/integration/risk/study notes: used for secure-path transaction attributes. Study it in tandem with `*_nonsecured_regs.h`; the contrast is architectural rather than structural.
