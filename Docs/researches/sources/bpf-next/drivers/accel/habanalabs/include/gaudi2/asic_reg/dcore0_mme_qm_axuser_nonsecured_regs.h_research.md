# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_axuser_nonsecured_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_axuser_nonsecured_regs.h`
Purpose: non-secured AXUSER configuration block for the queue manager.  
Important symbols/configuration: the standard AXUSER attribute set at base `0x40CAB80`, distinct from the secured variant only by block identity and addresses.  
Dependencies/integration/risk/study notes: integrates with non-secure transaction classes. Risk is mixing this with the secured block and unintentionally weakening isolation assumptions.
