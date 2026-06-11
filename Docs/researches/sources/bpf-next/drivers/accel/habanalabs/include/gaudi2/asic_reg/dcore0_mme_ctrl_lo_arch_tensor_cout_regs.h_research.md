# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_cout_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_cout_regs.h`
Purpose: tensor descriptor registers for the output tensor `COUT`.  
Important symbols/configuration: same descriptor structure as tensors `A` and `B`, starting at `0x40CB0F0`.  
Dependencies/integration/risk/study notes: integrates with result layout and output AGU programming. Good study note: `COUT` combines both tensor-shape metadata here and separate AGU output ROI base-offset blocks in the AGU headers.
