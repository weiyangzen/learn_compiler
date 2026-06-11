# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_shrd_lbw_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_mstr_if_rr_shrd_lbw_regs.h`
Purpose: shared low-bandwidth range-register block for router access control/diagnostics.  
Important symbols/configuration: same structural groups as the shared HBW and private LBW headers, with secure/private min/max ranges and RAZWI status.  
Dependencies/integration/risk/study notes: completes the matrix of shared/private and HBW/LBW range controls. Good study note: the heavy duplication strongly implies generated security window tables in silicon.
