# Research: sources/bpf-next/drivers/gpio/gpio-merrifield.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-merrifield.c`
- Purpose: Thin PCI wrapper for Intel Merrifield GPIO, delegating most implementation to the shared Tangier GPIO core.
- Important symbols/configuration: `MRFLD_NGPIO = 192`; large `mrfld_gpio_ranges[]` table mapping GPIO numbers to pinctrl ranges; `mrfld_gpio_get_pinctrl_dev_name()`.
- Dependencies/integration: PCI driver; BAR1 is briefly mapped to read `irq_base` and `gpio_base`, then BAR0 is mapped for the real register block; final registration goes through `devm_tng_gpio_probe()`.
- Risks/study notes: the real logic is in `gpio-tangier.h`/shared code, so this file is mainly topology and resource discovery; pinctrl device name is taken from ACPI `INTC1002` if present, else hardcoded.
