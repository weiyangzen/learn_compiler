# Research: sources/bpf-next/drivers/gpio/gpio-tegra.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tegra.c`
- Purpose: legacy NVIDIA Tegra GPIO controller driver with GPIO, chained IRQ, debounce, PM save/restore, and PMC parent-domain integration.
- Important symbols/config: `struct tegra_gpio_info`, `struct tegra_gpio_bank`, SoC config tables for Tegra20/30/210, masked upper-register write scheme, two IRQ chip variants (`tegra_gpio_irq_chip`, `tegra210_gpio_irq_chip`).
- Dependencies/integration: uses pinctrl request/direction helpers, per-bank parent IRQs from platform resources, optional PMC parent domain discovery, debugfs, and PM ops.
- Risks/study notes: bank/port/bit math and SoC-specific strides are central to correctness; suspend switches interrupt enables to `wake_enb`, so wake bookkeeping is part of functional behavior, not just PM metadata.
