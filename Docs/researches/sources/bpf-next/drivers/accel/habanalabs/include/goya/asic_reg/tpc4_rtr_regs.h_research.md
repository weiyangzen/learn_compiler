# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_rtr_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_rtr_regs.h`
Offset table for `TPC4_RTR`, again exposing HBW/LBW arbitration, debug, split, range-hit/mask/base, regulator, and scrambling registers. The file’s purpose is interconnect/router configuration for TPC4 rather than compute or queue configuration. Risks/study notes: repeated structure across TPC routers suggests tooling-generated consistency, but there are no compile-time guards against mixing router families or misusing mask/base pairs.
