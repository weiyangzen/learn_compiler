# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_shrd_hbw_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_shrd_hbw_regs.h`
Purpose: shared high-bandwidth range-register block for router master interface protection/routing.  
Important symbols/configuration: mirrors the private HBW block with secure/private short/full ranges, PCIe enables, hit registers, RAZWI address capture, and error-response controls.  
Dependencies/integration/risk/study notes: this likely governs shared rather than private address windows. Risk is policy overlap between shared and private range tables; software must understand precedence elsewhere.
