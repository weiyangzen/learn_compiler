# Research: sources/bpf-next/drivers/gpio/gpio-wm8994.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-wm8994.c`
- Purpose: GPIO support for WM8994-family codecs, including WM8958-specific line restrictions, pinconf output mode control, IRQ mapping, and debugfs function decoding.
- Important symbols/config: `wm8994_gpio_request()` rejects several offsets on WM8958; `WM8994_GPIO_1 + offset` stores direction, level, polarity, pull, output config, and alternate function selection.
- Dependencies: WM8994 MFD/core helpers, regmap IRQ data from the parent, optional platform data `gpio_base`.
- Integration role: probe clones `template_chip`, sets `ngpio = WM8994_GPIO_MAX`, and registers a sleeping gpiochip under the codec MFD.
- Risks/study notes: GPIO and alternate-function state share one register, so debugfs is important for interpretation; `.to_irq` delegates to `regmap_irq_get_virq()` rather than a fixed mapping; unsupported WM8958 pins are rejected at request time, not probe time.
