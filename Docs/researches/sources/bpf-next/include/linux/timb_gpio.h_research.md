# Research: sources/bpf-next/include/linux/timb_gpio.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timb_gpio.h`
- Purpose: platform-data schema for the Timberdale GPIO driver.
- Important symbols: `struct timbgpio_platform_data` with `gpio_base`, `nr_pins`, `irq_base`.
- Dependencies: none beyond basic types.
- Integration role: board code passes numbering and IRQ capability information to the GPIO driver.
- Risks/study notes: negative sentinel values (`-1`) have semantic meaning for dynamic allocation and no-IRQ support; `nr_pins` is expected to be 1-32 by comment, but not enforced here.
