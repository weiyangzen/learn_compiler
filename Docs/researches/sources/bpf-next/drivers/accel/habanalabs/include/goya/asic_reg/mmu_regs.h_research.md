# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mmu_regs.h

Source group: `group-001009-d4d4c75db2eb`
Grouped report: `Docs/researches/groups/group-001009-d4d4c75db2eb_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/mmu_regs.h`
Register-offset map for the MMU control block. The file defines a compact set of addresses for FIFO thresholds, MMU enable, ordering/feature configuration, VA ordering masks, DDR/scrambler settings, init-busy and SPI registers, and page/access fault capture registers.

It is the offset-side companion to `mmu_masks.h`. Integration role is providing the MMIO locations needed to initialize translation behavior and diagnose MMU faults affecting accelerator clients such as MME. Risks: although small, this is high-impact control space; wrong writes could disable translation, alter global ordering, or hide fault reporting. Study note: the small footprint and coarse-grained knobs suggest the detailed page-table machinery lives elsewhere, while this block is the top-level policy and error-capture interface.
