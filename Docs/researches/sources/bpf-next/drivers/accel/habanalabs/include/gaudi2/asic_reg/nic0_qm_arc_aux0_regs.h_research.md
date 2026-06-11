# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm_arc_aux0_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qm_arc_aux0_regs.h`
Purpose: auto-generated register map for the ARC auxiliary block attached to NIC0 QM (`QMAN_ARC_AUX`).

Important symbols/configuration: covers ARC run/halt/reset (`RUN_HALT_REQ/ACK`, `ARC_RST*`), memory window bases for SRAM/PCIe/HBM, context IDs and offsets, software interrupts, SEI/REI/ECC reporting, scratchpads, CBU/LBU AXI override knobs, DCCM queue descriptors/occupancy/drop policy, LBW/CBU fork windows, ARC region configuration, DCCM termination control, and ordering control.

Dependencies: logically paired with `nic0_qm0_regs.h`; many register names mirror the PDMA ARC auxiliary block, indicating a common ARC/QMAN firmware control pattern.

Integration role: gives the host control over the embedded ARC firmware environment behind the NIC queue manager, including boot vectoring, interrupt injection, queue-backed messaging, and bus attribute overrides.

Risks: many registers affect protection, response forcing, and address translation windows; misuse could mask real errors or route traffic incorrectly. Because this is firmware-adjacent control, ordering between reset, region setup, and queue enabling likely matters even though sequencing is not documented here.

Study notes: the most reusable clusters are ARC lifecycle control, SEI/ECC diagnostics, and DCCM queue management. The parallelism with `pdma0_qm_arc_aux_regs.h` suggests a shared internal ARC control model across engines.
