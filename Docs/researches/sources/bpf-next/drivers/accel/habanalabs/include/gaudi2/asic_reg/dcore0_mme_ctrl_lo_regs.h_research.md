# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_regs.h`
Purpose: primary MMIO address map for `DCORE0_MME_CTRL_LO`.  
Important symbols/configuration: defines addresses for architecture status/cmd, sync objects, tensor stride summary registers, queue manager control, PCU/EU tuning, interrupts, BIST, debug, and ETF wrap control.  
Dependencies/integration/risk/study notes: this is the address companion to `dcore0_mme_ctrl_lo_masks.h` and the descriptor sub-block headers. Study it as the top-level index for where each descriptor/control area sits in the MME low-control address space.
