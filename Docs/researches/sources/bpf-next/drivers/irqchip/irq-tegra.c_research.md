# Research: sources/bpf-next/drivers/irqchip/irq-tegra.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-tegra.c`
Purpose: hierarchical Tegra legacy interrupt controller (ICTLR/LIC) driver sitting below a parent GIC. Important symbols are `struct tegra_ictlr_info`, SoC match tables controlling `num_ictlrs`, per-bank mask/eoi/retrigger methods, PM wake-state save/restore, and domain alloc logic that chooses the correct ICTLR base by `hwirq / 32`. Dependencies are DT hierarchy, syscore suspend, and GIC-compatible parent specifiers. Integration role: init maps multiple ICTLR banks, disables interrupts, creates a hierarchy domain, and exposes each child IRQ with parent-backed chip ops plus optional wake bookkeeping. Risks/study notes: the driver tolerates DT bank count mismatches with a warning, not failure; wake handling is local only and intentionally skips parent wake configuration.
