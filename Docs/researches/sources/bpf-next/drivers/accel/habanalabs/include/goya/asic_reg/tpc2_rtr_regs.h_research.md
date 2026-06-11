# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_rtr_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc2_rtr_regs.h`
Purpose: auto-generated MMIO addresses for the `TPC2_RTR` router/fabric block.

Important symbols/configuration: same traffic-class decomposition as `TPC1_RTR`, with HBW/LBW and RD/WR request/response arbitration, debug arbiters, split configuration, 8 HBW range slots, 16 LBW range slots, regulator results, and scrambling control.

Dependencies/integration role: per-instance register map for routing/interconnect tuning on TPC2. Field-level use depends on masks not included here.

Risks: many repeated symbolic patterns mean the caller must be rigorous about indexing and traffic-direction selection; control knobs here likely affect data movement globally for the engine.

Study notes: structurally identical to `TPC1_RTR`; the main value of the file is the TPC2-specific base range (`0xE80100` onward).
