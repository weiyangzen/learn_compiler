# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_regs.h`
Address map for the `DCORE0_EDMA0_QM` `QMAN` block. It lays out the full queue-manager register space: global config/errors, PQ/CQ arrays, CP message/fence/state registers, PQC backing store, arbitration tables, ARC CQ, address windows, SEI, error reporting, L2H filters, indirect APB access, and perf counters. Dependency is directly on `dcore0_edma0_qm_masks.h` for field meaning and on ARC AUX/AXUSER side blocks for adjacent control domains. Integration role is the concrete MMIO map that low-level queue-manager code uses for queue setup and runtime control. Study note: the register file is heavily arrayed; any software abstraction should encode indices instead of open-coding address arithmetic.
