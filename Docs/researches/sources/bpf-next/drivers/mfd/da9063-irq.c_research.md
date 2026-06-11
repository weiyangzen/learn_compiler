# Research: sources/bpf-next/drivers/mfd/da9063-irq.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9063-irq.c`
- Purpose: regmap IRQ controller for DA9063 and DA9063L with variant-specific interrupt inventories.
- Important symbols/config: `da9063_irq_chip` exposes full RTC-related interrupts, while `da9063l_irq_chip` omits alarm/tick for the cut-down device; both use four event registers with `init_ack_masked = true`.
- Dependencies/integration: `da9063_irq_init()` chooses the correct regmap IRQ chip from `da9063->type` and installs it with `devm_regmap_add_irq_chip()`.
- Risks: hard failure when `chip_irq` is absent means no no-IRQ fallback; log message typo `"reguest"` is harmless but shows this path is lightly polished.
- Study notes: logical IRQ numbers are shared between DA9063 and DA9063L, but supported subsets differ.
