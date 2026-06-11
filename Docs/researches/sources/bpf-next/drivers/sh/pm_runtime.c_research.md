# Research: sources/bpf-next/drivers/sh/pm_runtime.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/pm_runtime.c`
- Purpose: minimal SH runtime-PM hookup that installs a default PM domain for platform devices using PM-clk helpers.
- Key symbols/config: `default_pm_domain`, `platform_bus_notifier`, and `sh_pm_runtime_init()` with `core_initcall`.
- Dependencies/integration: relies on generic PM domain / PM clock infrastructure and applies it to `platform_bus_type`.
- Risks: intentionally thin; behavior is mostly delegated to `USE_PM_CLK_RUNTIME_OPS` and `USE_PLATFORM_PM_SLEEP_OPS`.
- Study notes: this is integration glue, not a full PM implementation.
