# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_regs.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_aux_regs.h`
- Purpose: auto-generated register offsets for Gaudi2 `ARC_FARM_ARC0_AUX`.
- Important symbols/config: register map spans ARC run/halt/reset control, region base/offset programming for SRAM/PCIe/CFG/HBM/general windows, per-context IDs and CID offsets, software interrupt registers, SEI/REI status/mask/clear, ECC diagnostics, scratchpads and traffic counters, CBU/LBU override/credit/attribute controls, DCCM queue state for eight queues, LBW/CBU fork windows, ARC region config array `[0..15]`, DCCM termination/security knobs, and AXI ordering controls.
- Dependencies: standalone address file; semantically paired with `arc_farm_arc0_aux_masks.h`.
- Integration role: main MMIO surface for controlling and observing an ARC scheduler/QMAN auxiliary block on Gaudi2.
- Risks: broad control scope means this block affects boot, memory translation, interrupts, and queueing; wrong programming could brick an ARC core or misroute traffic. Consumers must use matching masks because names alone do not encode width/placement.
- Study notes: address layout is grouped by function, not strictly by software use case: control at `0x4E881xx`, interrupts/ECC around `0x4E882xx`, counters/overrides in `0x4E883xx-0x4E884xx`, queue state in `0x4E885xx`, and region/fork/ordering logic later.
