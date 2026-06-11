# Research: sources/bpf-next/drivers/clk/davinci/psc.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/psc.c`
Purpose: generic DaVinci PSC/LPSC clock driver implementing gate-like enable/disable, genpd integration, reset-controller integration, DT provider setup, and platform probing.

Important symbols/configuration: PSC register offsets (`PTCMD`, `MDSTAT`, `MDCTL`, etc.), `davinci_lpsc_clk`, `davinci_psc_data`, `davinci_lpsc_config()`, `davinci_lpsc_clk_register()`, `davinci_psc_genpd_attach_dev()/detach_dev()`, reset ops and `davinci_psc_reset_of_xlate()`, `davinci_psc_register_clocks()`, `of_davinci_psc_clk_init()`, `postcore_initcall(davinci_psc_driver_init)`.

Dependencies: regmap MMIO wrapper, common clock framework, PM domains, pm_clk helpers, reset controller framework, OF clock/reset providers, clkdev lookups.

Integration role: turns each PSC module descriptor into a controllable clock, optional PM domain, and optional reset source; then publishes either clkdev aliases or OF onecell providers depending on boot model.

Risks: polling loops use zero timeout parameters in `regmap_read_poll_timeout()`, implying busy waits with no explicit upper bound; `davinci_lpsc_clk_register()` ignores the return value from `clk_hw_register_clkdev()` when creating genpd lookup aliases; `best_dev_name()` relies on `compatible` string length rather than canonical device name, which is intentional but non-obvious.

Study notes: enable/disable is more than a gate write; it may transition power domains, assert `FORCE`, wait for PTSTAT, and confirm module state. The genpd attach path looks clocks up again through clkdev to hand ownership to `pm_clk`.
