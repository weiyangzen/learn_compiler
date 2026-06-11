# Research: sources/bpf-next/drivers/gpio/gpio-tps6586x.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tps6586x.c`
- Purpose: simple TPS6586x PMIC GPIO driver with output support and IRQ mapping helper.
- Important symbols/config: `TPS6586X_GPIOSET1/2`, `direction_output()` programs mode bits in `GPIOSET1`, `to_irq()` maps PMIC interrupt sources `TPS6586X_INT_PLDO_0 + offset`.
- Dependencies/integration: depends on parent TPS6586x MFD accessors and optional platform `gpio_base`.
- Risks/study notes: code explicitly notes missing dedicated-input handling; API surface includes `get()` and `to_irq()`, but no input direction path is implemented.
