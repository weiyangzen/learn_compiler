# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_masks.h`
Bitfield definitions for `DCORE0_EDMA0_CORE` (`DMA_CORE`). It is effectively the EDMA0 instance-specific copy of the KDMA engine mask set: enable/halt/flush, HBW/LBW policy and rate limits, error cause reporting, runtime status, debug, L2H mask/compare, power-loopback, and APB enable controls. Dependency is on the matching regs header, and conceptually on the EDMA0 context/AXUSER headers for end-to-end transfer programming. Integration role is engine-level control and diagnostics for EDMA0. Risks mirror KDMA: many similarly named HBW/LBW fields, plus packed error/status registers that software must mask precisely.
