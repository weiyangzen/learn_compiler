# Research: sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.c`
- Purpose: generation-1 hardware description and glue for register addresses, stat offsets, masks/shifts, IRQ programming, and capability limits.
- Important symbols: `i40iw_regs[]`, `i40iw_stat_offsets[]`, `i40iw_masks[]`, `i40iw_shifts[]` populate the generic `irdma_sc_dev` tables; `i40iw_irq_ops` provides gen1 CEQ/AEQ/IRQ callbacks; `i40iw_init_hw()` installs everything into `dev`.
- Dependencies: uses register constants/macros from `i40iw_hw.h`, common register indexes from `irdma.h`, and `irdma_cfg_aeq` from shared code.
- Integration role: `irdma_sc_dev_init()` can call this generation-specific initializer so the generic paths in `hw.c` can use `dev->hw_regs`, `dev->irq_ops`, and capability fields without per-gen branching.
- Risks/study notes: `dev->hw_regs[i]` is filled as `i40iw_regs[i] + hw_addr`, except the DB region entry which uses `NULL`; callers must treat that slot as an offset base, not a real MMIO pointer. Capability caps here are the hard upper bounds before HMC/FPM further constrains them.
