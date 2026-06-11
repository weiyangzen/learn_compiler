# Research: sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.c`
- Purpose: generation-2 hardware descriptor setup for register maps, masks/shifts, IRQ ops, stat layout, and capability defaults.
- Important symbols: `icrdma_regs[]`, `icrdma_masks[]`, `icrdma_shifts[]`, `icrdma_hw_stat_map[]`; `icrdma_irq_ops` adds CEQ programming and interrupt enable/disable; `icrdma_init_hw()` fills `irdma_sc_dev`.
- Dependencies: uses `icrdma_hw.h` constants and common generic enums from `irdma.h`.
- Integration role: provides the gen2 implementation detail layer consumed by shared queue, interrupt, and stats paths.
- Risks/study notes: IRQ MMIO indexing differs between gen1 and later hardware, and the code branches on `hw_rev` inside `icrdma_ena_irq()` / `icrdma_disable_irq()`. The stat map encodes split-field placement (`lo`/`hi` bit offsets) and is easy to misuse if readers assume linear counters.
