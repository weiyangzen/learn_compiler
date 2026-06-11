# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_sbte0_mstr_if_axuser_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_sbte0_mstr_if_axuser_regs.h`
Purpose: AXUSER attributes for the `SBTE0` master interface.  
Important symbols/configuration: standard HB/LB AXUSER register family at `0x40D1A80..0x40D1ACC`.  
Dependencies/integration/risk/study notes: integrates memory transaction metadata for SBTE accesses. The repeated AXUSER schema across subsystems suggests a common programming abstraction in the driver.
