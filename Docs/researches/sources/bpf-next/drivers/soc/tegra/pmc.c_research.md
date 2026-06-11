# Research: sources/bpf-next/drivers/soc/tegra/pmc.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/pmc.c`
Purpose: primary Tegra PMC driver covering early boot mapping, powergating, restart/poweroff hooks, IO pad power/voltage control, wake IRQ routing, pinctrl exposure, and PMC clock outputs across many SoCs.

Important symbols/configuration:
- Global singleton `static struct tegra_pmc *pmc`.
- Core abstractions: `struct tegra_pmc_soc`, `struct tegra_powergate`, `struct tegra_io_pad_soc`, `struct tegra_pmc_regs`, `struct tegra_wake_event`.
- Early init `tegra_pmc_early_init()` maps PMC registers, picks SoC data from `tegra_pmc_match`, detects TZ-only access on some SoCs, seeds available powergate bitmap, and sets interrupt polarity from DT.
- Probe path `tegra_pmc_probe()` replaces early mappings, parses DT suspend timings, installs reboot/sys-off handlers, initializes pinctrl/regmap/power domains/IRQ domain, then swaps `pmc->base` to the managed mapping.
- Public APIs include powergate control, IO pad power/voltage control, PMC lookup helpers, and suspend-mode helpers.

Dependencies:
- Clk, reset, OPP/regulator, genpd, pinctrl, syscore, regmap, irqdomain, sys-off, OF APIs, and public Tegra headers.
- Fuses indirectly matter via consumers such as voltage couplers, but this file itself uses PMC/DT state, not fuse tables, for most logic.

Integration role:
- Central hardware policy hub for Tegra SoCs.
- Exposes generic PM domains from DT `powergates` / `core-domain` children.
- Provides wake-event translation between PMC wake sources and Linux IRQs.
- Exposes IO pads as pinctrl groups with `PIN_CONFIG_POWER_SOURCE` and `PIN_CONFIG_MODE_LOW_POWER`.

Risks:
- Single global object and early-to-runtime remap handoff mirror the fuse driver’s singleton design.
- TrustZone-restricted parts depend on SMC read/write emulation; mixed direct vs secure access is subtle.
- Many SoC tables are hardcoded and compile-time selected; an incorrect table entry would affect power, wake, or pad control globally.
- Several helper paths degrade via warnings rather than hard failure, especially in wake IRQ processing and legacy DT fallbacks.
- The file mixes early init, runtime control, and large SoC data catalogs, so call-path tracing is nontrivial.

Study notes:
- For power domains, follow `tegra_powergate_add()` -> `tegra_powergate_power_up/down()`.
- For wake handling, focus on `tegra186_pmc_irq_set_*`, `tegra186_pmc_wake_syscore_*`, and IRQ domain allocation.
- For pad configuration, the key seam is `tegra_io_pad_*` plus pinconf wrappers.
- The lower half of the file is mostly SoC-specific static data.
