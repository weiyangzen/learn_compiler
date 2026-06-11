# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_regs.h`
Register offsets for the `DCORE0_HMMU0_MMU` MMU block. It covers core MMU controls, fault capture, interrupts, credits, page-size and cache-slice configuration, security/private region tables, illegal-address capture, RAZWI reporting, and source-number override. Dependency is on `dcore0_hmmu0_mmu_masks.h` for field layouts. Integration role is the address layer for configuring translation, fault handling, and memory protection of this HMMU. Study note: the many repeated `_0..7` range registers imply multiple secure/private windows; software should treat them as indexed tables.
