# Research: sources/bpf-next/drivers/iio/adc/stm32-adc-core.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-adc-core.c`
- Purpose: shared STM32 ADC block/core driver that manages common clocks, regulators, analog-switch supply routing, shared IRQ fanout, runtime PM, and child ADC instance population.
- Important symbols/config: `stm32_adc_priv_cfg` parameterizes family differences: common register map, clock-selection routine, max clock, optional IP identification, syscfg capabilities, IRQ topology, and max ADC count. `stm32_adc_irq_probe()` creates an IRQ domain so per-instance drivers receive logical interrupts from shared/common IRQ lines.
- Dependencies/integration: child instance driver is `stm32-adc.c`; this file provides `struct stm32_adc_common` through platform child population. Also depends on regulators (`vdda`, `vref`, optional `vdd`, `booster`), optional syscfg regmap, clocks `adc`/`bus`, and runtime PM.
- Risks: clock selection is heavily SoC-specific and sensitive to duty-cycle constraints; wrong clock tree data can reject otherwise present hardware. Supply-switch logic for low-VDDA cases combines syscfg state with regulator state, so suspend/resume correctness depends on those external components behaving consistently.
- Study notes: the most important abstraction boundary is that common hardware state lives here, while per-instance sequencing/conversion logic is delegated to child devices created by `of_platform_populate()`.
