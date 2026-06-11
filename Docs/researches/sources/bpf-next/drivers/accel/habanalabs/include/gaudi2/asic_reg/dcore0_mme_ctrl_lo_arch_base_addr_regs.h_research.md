# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_base_addr_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_base_addr_regs.h`
Purpose: base-address descriptor block for MME tensors/outputs.  
Important symbols/configuration: low/high 32-bit halves for `COUT1`, `COUT0`, `A`, and `B` at `0x40CB008..0x40CB024`, indicating explicit 64-bit address programming.  
Dependencies/integration/risk/study notes: central to descriptor setup because tensor/stream addresses feed the AGU and tensor descriptor blocks. Risk is endianness/order confusion between `LOW` and `HIGH`, especially if software packs 64-bit DMA addresses manually.
