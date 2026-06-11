# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_rtr_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_rtr_regs.h`
Auto-generated register definitions for `TPC3_RTR` (`Prototype: TPC_RTR`), covering arbitration knobs for HBW/LBW read/write paths, debug arbiters, split/rate-control registers, address-range masks/bases, regulator result registers, and scrambler controls. It integrates as the routing/interconnect tuning surface for TPC3 traffic rather than execution state. Risks/study notes: this file is pure offsets, so ordering and naming are the only ABI; visible typo `WPLIT_WR_TST_TOLEN` indicates consumers must trust exact generated names, not normalized spelling.
