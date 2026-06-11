# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_arc_aux_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_arc_aux_regs.h`
Purpose: massive address map for the rotator-0 queue manager’s ARC auxiliary block, covering ARC control, memory windows, interrupts, queueing, and bus overrides.

Important symbols/configuration: early registers handle ARC lifecycle (`RUN_HALT_REQ/ACK`, `RST_VEC_ADDR`, `ARC_RST*`, `WAKE_UP_EVENT`). Middle sections define address windows for SRAM/PCIe/CFG/HBM and general-purpose regions, per-context IDs and CID offsets, software interrupts, SEI/REI/ECC reporting, scratchpads, CBU/LBU AXI overrides, DCCM queue state (`BASE_ADDR`, `SIZE`, `PI`, `CI`, `PUSH_REG`, occupancy/valid-entry masks), and fork/region configuration for LBW/CBU/DCCM transactions.

Dependencies: tightly coupled with `rot0_qm_regs.h` and likely the ARC firmware running inside the QM complex. Engine-count style arrays here are internal to the ARC/QM block rather than global Gaudi2 topology.

Integration role: this is the firmware-facing control plane for the QM’s ARC microcontroller. It exposes queue state, address translation windows, debug/telemetry, and bus policy knobs that likely underpin command processing for rotator jobs.

Risks: this block mixes reset/control, MMIO windowing, and security-sensitive bus overrides. Wrong values can redirect traffic, disable protections, or break firmware-queue semantics. The sheer breadth of registers increases the chance of programming sequence bugs.

Study notes: group the file mentally into five areas: ARC run/reset, address-window setup, interrupt/error reporting, DCCM queue management, and bus/window override policy. The repeated `*_0..7` DCCM queue sets imply eight firmware-managed queues.
