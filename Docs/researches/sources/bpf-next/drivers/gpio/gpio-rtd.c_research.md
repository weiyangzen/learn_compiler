# Research: sources/bpf-next/drivers/gpio/gpio-rtd.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rtd.c`
- Purpose: Realtek DHC SoC GPIO driver with SoC-specific register offset tables, GPIO debounce programming, and two chained parent IRQs for assert/deassert status paths.
- Important symbols/config: `rtd_gpio_info` tables per compatible, helper offset calculators, discrete debounce mapping (`1us`..`30ms`), `rtd_gpio_irq_handle()`, `rtd_gpio_irq_set_type()` only accepting edge modes.
- Dependencies/integration: OF match selects one of several layout descriptors; probe maps separate GPIO and IRQ register blocks and wires a `gpio_irq_chip` with two parents.
- Risks: status registers are unusual: 31 GPIO bits plus a write-enable bit, so indexing is easy to get wrong; deassert IRQ handling breaks on the first non-both-edge line in a status word, which may skip later bits; debounce support is only for a fixed set of values.
- Study notes: direction decides whether `get()` reads input or output data; debounce encoding differs between misc/iso variants through `get_deb_setval()` callbacks.
