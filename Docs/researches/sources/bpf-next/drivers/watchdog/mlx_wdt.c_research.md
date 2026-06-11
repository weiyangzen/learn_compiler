# Research: sources/bpf-next/drivers/watchdog/mlx_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/mlx_wdt.c`
- Purpose/integration: Mellanox platform watchdog driver that interprets platform data descriptors to support several hardware watchdog types on top of a parent regmap.
- Key symbols/dependencies: `mlxreg_wdt_config()` scans `pdata->data[]` labels (`action`, `timeout`, `timeleft`, `ping`, `reset`) to bind register roles; `mlxreg_wdt_set_timeout()` has distinct code paths for type1 logarithmic timeouts, type2 byte timeouts, and type3 16-bit timeouts.
- Risks/study notes: Correct operation depends on platform-data label strings and feature bits rather than DT/ACPI parsing here; type1 timeout is rounded down to the closest power-of-two-backed value and then written back as the effective timeout; bootstatus comes from a reset-cause register only if platform data exposes it.
