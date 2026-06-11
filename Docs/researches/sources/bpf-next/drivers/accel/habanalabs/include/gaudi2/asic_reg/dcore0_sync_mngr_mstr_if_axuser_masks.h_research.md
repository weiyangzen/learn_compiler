# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_masks.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_sync_mngr_mstr_if_axuser_masks.h`
Purpose: masks/shifts for the sync-manager master-interface AXUSER registers.  
Important symbols/configuration: detailed field packing for ASID, MMU bypass, ordering, no-snoop, write reduction, read atomic, QoS, reserved HB bits, cpage/core tags, coordinates, override registers, LB lock/reserved bits, and LB override.  
Dependencies/integration/risk/study notes: pairs with `dcore0_sync_mngr_mstr_if_axuser_regs.h`; unlike the plain AXUSER address headers elsewhere, this one exposes exact subfield layouts. Risk is especially high around reduction and atomic fields because they encode multi-bit semantic options, not just booleans.
