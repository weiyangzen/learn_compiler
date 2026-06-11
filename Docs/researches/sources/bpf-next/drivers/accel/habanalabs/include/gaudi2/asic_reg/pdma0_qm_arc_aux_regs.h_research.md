# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_arc_aux_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_arc_aux_regs.h`
Purpose: ARC auxiliary register map for the PDMA0 queue manager.

Important symbols/configuration: nearly identical to NIC QM ARC AUX: ARC lifecycle control, memory window bases, context IDs, SW interrupts, SEI/REI/ECC status, scratchpads, CBU/LBU AXI overrides, DCCM queue management, fork windows, ARC region config, DCCM termination/security, AXI ordering control.

Dependencies: complements PDMA QM registers not included in this subset, and matches the generic ARC-related offsets derived in `gaudi2_regs.h`.

Integration role: controls the embedded ARC associated with PDMA’s queue manager, including boot/setup, firmware communication queues, and bus-side overrides.

Risks: same as other ARC AUX blocks: sequencing and protection attributes are sensitive, and multiple registers can force responses or remap windows.

Study notes: useful to compare against `nic0_qm_arc_aux0_regs.h`; the repeated design indicates a reusable programming model for all QMAN ARC instances.
