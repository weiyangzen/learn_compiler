# Research: sources/bpf-next/drivers/bus/tegra-gmi.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/tegra-gmi.c`
- Purpose: Tegra GMI/SNOR bus driver. It parses one child’s timing/CS configuration from DT, enables/reset-programs the controller, and populates the child device.
- Important symbols: `struct tegra_gmi`, register field macros for `CONFIG/TIMING0/TIMING1`, `tegra_gmi_parse_dt()`, `tegra_gmi_enable()/disable()`, and the OF matches for Tegra20/Tegra30.
- Dependencies/integration: uses one MMIO resource, one clock, one reset, common Tegra OPP init, DT child properties (`nvidia,snor-*`, `reg`/`ranges`), runtime PM for clock gating, and `of_platform_default_populate()`.
- Risks/study notes: only one child device is really supported because address decoding is not implemented; `tegra_gmi_enable()` turns on runtime PM but remove never disables it explicitly; DT parsing mixes `ranges` fallback to `reg`, so binding correctness matters for CS selection.
