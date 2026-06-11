# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_nrtr_regs.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_nrtr_regs.h`
This file differs from the earlier router headers: it maps `TPC7_NRTR` (`Prototype: IF_NRTR`), exposing max-credit registers, debug arbiters, split control, range filter banks, regulator results, and scrambling, but no separate HBW/LBW read/write arbitration matrices. Integration role appears to be a lighter “interface NRTR” variant for TPC7. Risks/study notes: consumers cannot assume all router headers are shape-compatible; `NRTR` and `RTR` blocks expose overlapping but not identical register families.
