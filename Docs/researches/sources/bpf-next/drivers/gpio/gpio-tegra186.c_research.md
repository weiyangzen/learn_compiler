# Research: sources/bpf-next/drivers/gpio/gpio-tegra186.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tegra186.c`
- Purpose: newer Tegra GPIO family driver for Tegra186+ with per-pin register windows, security/VM filtering, hierarchical IRQs, pin ranges, and optional hardware timestamping.
- Important symbols/config: `struct tegra_gpio_soc`, `struct tegra_gpio_port`, `tegra186_gpio_get_base()`, `tegra186_gpio_is_accessible()`, `init_valid_mask`, route mapping, many SoC port tables and OF/ACPI match entries.
- Dependencies/integration: integrates with DT/ACPI, parent wakeup/PMC IRQ domains, optional HTE timestamps, and pinctrl group-range registration through compatible pinmux nodes.
- Risks/study notes: inaccessible pins are filtered via security/VM registers rather than removed from the controller description; route mapping currently collapses multi-IRQ-per-bank hardware to one parent IRQ per bank for simplicity.
