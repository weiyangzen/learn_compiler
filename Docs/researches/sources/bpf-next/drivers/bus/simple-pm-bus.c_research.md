# Research: sources/bpf-next/drivers/bus/simple-pm-bus.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/simple-pm-bus.c`
- Purpose: generic “simple power-managed bus” wrapper. It acquires all clocks for a bus node, enables runtime PM, and populates children while staying transparent for certain pure-bus compatibles.
- Important symbols: `struct simple_pm_bus`, `simple_pm_bus_probe()`, runtime/system PM callbacks, `ONLY_BUS`, and `simple_pm_bus_of_match[]`.
- Dependencies/integration: DT-driven platform driver; clocks are managed in bulk with `devm_clk_bulk_get_all()`, children are instantiated via `of_platform_populate()`, and suspend/resume is delegated to runtime PM force helpers.
- Risks/study notes: matching behavior is subtle by design: `"simple-bus"`, `"simple-mfd"`, `"isa"`, and `"arm,amba-bus"` only bind when this driver is the most specific match. `of_platform_populate()` return is ignored, so child population failures do not fail probe.
