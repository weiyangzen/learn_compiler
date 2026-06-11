# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_rtr_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_rtr_regs.h`
Auto-generated `TPC6_RTR` register list for traffic arbitration and routing around TPC6, including HBW/LBW arbiters, split control, range filters, regulator outputs, and scrambling support. It is part of the memory/interconnect path rather than kernel descriptor programming. Risks/study notes: there are many mask/base register banks with numbered suffixes; consumer code must preserve pairing and index discipline.
