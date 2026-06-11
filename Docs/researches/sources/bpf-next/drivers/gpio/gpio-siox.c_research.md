# Research: sources/bpf-next/drivers/gpio/gpio-siox.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-siox.c`
- Purpose: GPIO implementation over the SIOX bus, exposing 20 lines where the first 12 are inputs sampled from inbound frames and the remaining 8 are outputs queued into outbound frames.
- Important symbols/config: `setdata[1]`, `getdata[3]`, `irq_enable`, `irq_status`, `irq_type[20]`, `gpio_siox_get_data()` computing software IRQ events from level/edge comparisons between successive samples.
- Dependencies/integration: `struct siox_driver` hooks `set_data` and `get_data` are central; GPIO chip is `can_sleep`, IRQ chip is threaded/nested.
- Risks: output changes are not immediate hardware writes, only values “clocked out in the next cycle”; IRQ behavior depends entirely on periodic `get_data()` traffic; only offsets `<12` are inputs and `>=12` are outputs.
- Study notes: the code manually clears `irq_status` before `handle_nested_irq()` because nested IRQ flow does not implicitly consume it here.
