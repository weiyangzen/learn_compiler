# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.c`
- Purpose: MSI/MSI-X vector allocation and top-half interrupt dispatch for `hibmcge`.
- Important symbols: `hbg_irqs[]` describes logical interrupt sources, masks, logging/reset policy, and handler callback; `hbg_irq_handle()` disables/acks triggered IRQs, bumps stats, and schedules NAPI or reset work; `hbg_irq_init()` allocates vectors and requests IRQs.
- Dependencies/integration: uses `hbg_hw_irq_*`, reset scheduling from `hbg_main.c`, and ring NAPI structs from `hbg_common.h`; `priv->vectors` becomes the shared interrupt metadata for debugfs/diagnose.
- Risks/study notes: TX/RX “interrupts” are special driver-only mask bits mapped onto separate mask registers in `hbg_hw`; many error IRQs are latched as fatal and only re-enabled manually, so studying `need_reset`/`re_enable` flags is key.
