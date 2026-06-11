# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_lbw_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_prvt_lbw_regs.h`
Purpose: private low-bandwidth range-register block for the router master interface.  
Important symbols/configuration: secure/private short and full ranges, hit status for AW/AR, RAZWI capture, happened latches, and error-response control.  
Dependencies/integration/risk/study notes: LBW variant of the private range filter; structurally similar to the HBW block but with 32-bit-style range registers. Study HBW/LBW together to understand how the router splits protection domains by bus width/path.
