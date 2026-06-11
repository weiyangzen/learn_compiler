# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_aux_regs.h

Source group: `group-001002-4280da632408`
Grouped report: `Docs/researches/groups/group-001002-4280da632408_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_aux_regs.h`
Purpose: auxiliary control/status space for the MME queue-manager ARC.  
Important symbols/configuration: includes run/halt/reset, reset vector, address windows for SRAM/PCIe/HBM, context IDs/CID offsets, software interrupts, ECC/error reporting, scratchpads, CBU/LBU overrides, DCCM queue management, fork windows, region configuration, ordering control, and DCCM security controls.  
Dependencies/integration/risk/study notes: this is a broad firmware-facing management block tying ARC execution, address translation windows, queue plumbing, and error handling together. Main risk is that many registers affect reset/state-machine safety; ordering and side effects matter even though the header does not describe them.
