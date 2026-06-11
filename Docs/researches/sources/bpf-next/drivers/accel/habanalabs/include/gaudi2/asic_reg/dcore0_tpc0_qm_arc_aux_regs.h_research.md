# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_arc_aux_regs.h

Source group: `group-001003-e0c6bf3b359a`
Grouped report: `Docs/researches/groups/group-001003-e0c6bf3b359a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_qm_arc_aux_regs.h`
- Purpose: large ARC auxiliary control/register map for the TPC0 queue-manager embedded ARC processor and its bus interfaces.
- Important symbols: ARC run/halt/reset/debug, address-window base/offset registers for SRAM/PCIe/CFG/HBM, context IDs, software interrupts, SEI/REI/ECC status, scratchpads, CBU/LBU AXI user/cache/prot/lock overrides, DCCM queue management arrays, LBW/CBU fork windows, region config, and ordering controls.
- Dependencies/integration: this is the firmware-facing control plane for the QMAN ARC; it bridges embedded control software, DCCM queues, and the external memory fabric.
- Risks/study notes: the block is security- and correctness-sensitive because it exposes address mapping, interrupt routing, and bus-override knobs; many arrays are encoded as numbered macros, so abstraction in driver/firmware code is essential.
