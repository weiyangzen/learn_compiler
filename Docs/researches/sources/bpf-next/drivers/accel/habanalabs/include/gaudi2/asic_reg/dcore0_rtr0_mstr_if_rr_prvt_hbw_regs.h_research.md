# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_hbw_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_hbw_regs.h`
Purpose: private high-bandwidth range-register block for the router master interface.  
Important symbols/configuration: short and full secure/private min/max ranges, PCIe enable bits, secure/private hit status for AW/AR, RAZWI address capture, hit latches, and error-response control.  
Dependencies/integration/risk/study notes: integrates address-range enforcement and diagnostics for HBW private traffic. Risk is security-sensitive: range mistakes can misclassify secure/private accesses or suppress useful fault signaling.
