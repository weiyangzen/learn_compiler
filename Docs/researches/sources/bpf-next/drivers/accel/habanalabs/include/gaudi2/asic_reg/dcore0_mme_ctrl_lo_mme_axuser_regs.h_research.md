# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_mme_axuser_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_mme_axuser_regs.h`
Purpose: AXI/AXUSER attribute register map for the MME control-low block’s master interface.  
Important symbols/configuration: fields for ASID, MMU bypass, ordering, snoop, reduction, atomic read, QoS, reserved bits, core/cpage tags, E2E coordinates, and explicit override registers for HB/LB channels.  
Dependencies/integration/risk/study notes: integrates with memory-transaction attributes rather than MME math behavior. Risk is security or coherency misconfiguration if ASID/order/snoop bits are programmed inconsistently with the system memory model.
