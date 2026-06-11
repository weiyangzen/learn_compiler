# Research: sources/bpf-next/drivers/gpio/gpio-max732x.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max732x.c`
- Purpose: GPIO expander driver for MAX732x/MAX7319 I2C parts, including mixed input/output/open-drain port layouts and optional IRQ support.
- Important symbols/configuration: per-model capabilities are packed into `max732x_features[]`; `max732x_setup_gpio()` decodes those 2-bit port descriptors into `dir_input`, `dir_output`, and group-A mask; output state is shadowed in `reg_out[2]`; optional IRQ support uses either merged or independent mask semantics depending on model.
- Dependencies/integration: I2C driver with OF and I2C ID tables; some 16-port parts need a second dummy I2C client for the other address block; platform data is optional under OF and only supplies `gpio_base`.
- Risks/study notes: interrupt code is compile-time gated by `CONFIG_GPIO_MAX732X_IRQ`; open-drain lines are treated as both input and output and direction-input is implemented by driving high; address decoding rejects clients not in the expected `0x50/0x60` address groups.
