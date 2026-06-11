# Research: sources/bpf-next/drivers/gpio/gpio-wm8350.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-wm8350.c`
- Purpose: minimal GPIO driver for Wolfson WM8350 PMIC.
- Important symbols/config: GPIO direction is a bit in `WM8350_GPIO_CONFIGURATION_I_O`; level is in `WM8350_GPIO_LEVEL`; `.to_irq` is a simple arithmetic mapping off `wm8350->irq_base`.
- Dependencies: WM8350 MFD register helpers, parent platform data for optional `gpio_base`, sleeping reg accesses.
- Integration role: probe instantiates a 13-line gpiochip from a template and registers it as a platform child of the PMIC.
- Risks/study notes: no atomic direction/value programming for outputs, so `direction_output` clears direction first and then sets value; IRQ mapping fails with `-EINVAL` if the PMIC core did not allocate an IRQ base.
