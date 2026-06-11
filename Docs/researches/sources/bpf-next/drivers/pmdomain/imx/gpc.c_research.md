# Research: sources/bpf-next/drivers/pmdomain/imx/gpc.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/imx/gpc.c`
- **Purpose:** Legacy i.MX6 GPC/PGC PM-domain driver. It exposes a small set of hardware domains and bridges them into genpd.
- **Important symbols/configuration:** `struct imx_pm_domain` wraps `generic_pm_domain` with `regmap`, optional `regulator`, reset-propagation clocks, register offset, and GPC control bit. `imx6_pm_domain_power_on/off()` implement the register protocol; static `imx_gpc_domains[]` describes ARM/PU/DISPLAY/PCI domains; `imx_gpc_old_dt_init()` handles old onecell DT bindings.
- **Dependencies:** Regmap MMIO, regulators, clocks, OF provider helpers, platform child devices. Errata handling comes from match data (`err009619_present`, `err006287_present`).
- **Integration role:** Registers either a onecell provider from the top-level GPC node or spawns per-domain child platform devices under a `pgc` child node; each child then registers a simple provider via core genpd APIs.
- **Risks:** Two DT models are supported in one driver, so init/remove symmetry is delicate. Static global domain descriptors are mutated at probe time (`flags`, `regmap`, `supply`), which makes sequencing and reuse assumptions important. `imx6_pm_domain_power_on()` logs timeout but still returns `0`, so hardware bring-up failures may be masked.
- **Study notes:** Separate the “old binding” path from the “child `pgc` nodes” path. The driver is mostly glue from fixed domain tables into generic provider registration.
