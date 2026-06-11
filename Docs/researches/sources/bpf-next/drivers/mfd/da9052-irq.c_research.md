# Research: sources/bpf-next/drivers/mfd/da9052-irq.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9052-irq.c`
- Purpose: regmap-backed IRQ controller for DA9052, plus helper wrappers exported to child drivers.
- Important symbols/config: `da9052_irqs[]` maps 32 PMIC interrupt bits across 4 event/mask registers; `da9052_regmap_irq_chip` uses `EVENT_A` as status/ack base and `IRQ_MASK_A` as mask base.
- Dependencies/integration: `da9052_irq_init()` installs the regmap IRQ chip on the parent interrupt and additionally requests virtual IRQ `DA9052_IRQ_ADC_EOM` to complete `da9052->done` for synchronous ADC reads from `da9052-core.c`.
- Risks: `enable_irq_wake(da9052->chip_irq)` is not paired with an explicit disable on exit; helper wrappers assume `irq_data` exists and only validate through `regmap_irq_get_virq()`.
- Study notes: this file is the synchronization bridge for `da9052_adc_manual_read()`.
