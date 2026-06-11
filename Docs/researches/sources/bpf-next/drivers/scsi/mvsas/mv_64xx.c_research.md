# Research: sources/bpf-next/drivers/scsi/mvsas/mv_64xx.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_64xx.c`
- Purpose: hardware-dispatch implementation for Marvell 64xx-family SAS/SATA HBAs.
- Important symbols: `mvs_64xx_init()` performs reset, ring/DMA programming, PHY setup, endian mode, interrupt coalescing, and IRQ mask setup; `mvs_64xx_phy_reset()/...enable()/...disable()/...set_link_rate()` control PHYs; `mvs_64xx_assign_reg_set()/...free_reg_set()` manage SATA register sets; `mvs_64xx_make_prd()` emits 64-entry PRD tables; `mvs_64xx_dispatch` exports the family vtable.
- Dependencies: shared helpers/macros from `mv_sas.h`, `mv_64xx.h`, and `mv_chips.h`; PCI config space for non-SoC parts; MMIO register programming throughout.
- Integration role: one branch of the `mvs_dispatch` abstraction used by `mv_init.c` and the common core.
- Risks: several routines busy-wait with no explicit timeout (`mvs_64xx_command_active()`), and SoC `isr_status()` returns a synthetic `1`, so the real filtering is deferred to later logic. The code also relies on many undocumented magic values for PHY tuning and reset behavior.
- Study notes: the init path is the best map of hardware expectations: reset controller, set addresses/rings, enable transmitters, hard-reset phys, clear IRQ state, then start queues and unmask interrupts.
