# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_arc_aux_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_arc_aux_regs.h`
Very large register map for `DCORE0_EDMA0_QM_ARC_AUX` (`QMAN_ARC_AUX`). Purpose spans ARC microcontroller lifecycle (`RUN_HALT`, reset vector, wakeup, reset requests), address window configuration (SRAM/PCIe/CFG/HBM/general-purpose bases), context-id and CID-offset tables, software interrupts, SEI/REI/ECC error reporting, CBU/LBU AXI override controls, DCCM queue management, fork-window routing, region configuration, DCCM security/termination controls, AXI ordering, and miscellaneous scratch/counter registers. Dependencies are on the queue manager and ARC/QMAN subsystem around it; no masks are provided here. Integration role is critical firmware/queue-manager plumbing, bridging ARC control, local memory queues, and bus window routing. Risks are high because many registers control address remapping and termination behavior; accidental programming could redirect or break ARC access paths. Study note: this is one of the richest control blocks in the prompt and likely central to ARC-based EDMA queue management.
