# Research: sources/bpf-next/drivers/mfd/mt6358-irq.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mt6358-irq.c`
- Shared IRQ backend for MT6357/MT6358/MT6359-family PMICs: describes top-level interrupt groups with `irq_top_t` tables, keeps software enable/cache bitmaps in `pmic_irq_data`, exposes an `irq_chip` that defers hardware writes until `pmic_irq_sync_unlock()`, and dispatches nested IRQs by reading top status then subgroup status registers.
- Integration role is selected by `mt6358_irq_init()` based on `chip->chip_id`, then used by `mt6397-core.c` for newer MediaTek PMICs. Study notes: enabling/disabling is purely software-state until sync-unlock, `irq_domain_xlate_twocell` allows DT two-cell IRQ specs, and all PMIC interrupt banks are hard-disabled during initialization before the threaded parent IRQ is requested.
