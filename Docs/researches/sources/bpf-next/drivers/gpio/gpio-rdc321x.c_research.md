# Research: sources/bpf-next/drivers/gpio/gpio-rdc321x.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rdc321x.c`
- Purpose: RDC321x GPIO driver backed by southbridge PCI config-space registers, exposed as a platform device fed by platform data.
- Important symbols/config: `struct rdc321x_gpio`, cached `data_reg[2]`, `rdc_gpio_set_value_impl()`, `rdc_gpio_config()` used both for “direction_output” and the input path.
- Dependencies/integration: requires `struct rdc321x_gpio_pdata` and named I/O resources `"gpio-reg1"`/`"gpio-reg2"`, uses `pci_{read,write}_config_dword()` under a spinlock, registers a plain `gpio_chip`.
- Risks: direction semantics are opaque because `rdc_gpio_config()` is reused for both directions and there is no `get_direction`; state is partly guessed by caching initial data registers at probe.
- Study notes: controller spans two 32-bit banks; GPIO numbering is fixed starting at base 0; this is a legacy non-DT, non-IRQ driver.
