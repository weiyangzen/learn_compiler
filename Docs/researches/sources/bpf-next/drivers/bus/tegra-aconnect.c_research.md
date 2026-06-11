# Research: sources/bpf-next/drivers/bus/tegra-aconnect.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/tegra-aconnect.c`
- Purpose: Tegra ACONNECT bus power wrapper. It obtains two clocks, enables runtime PM, populates children, and gates clocks during runtime/system suspend.
- Important symbols: `struct tegra_aconnect`, `tegra_aconnect_probe()`, runtime PM callbacks, and the OF match for `"nvidia,tegra210-aconnect"`.
- Dependencies/integration: platform driver using two named clocks (`ape`, `apb2ape`), OF child population, and PM runtime force helpers for system sleep.
- Risks/study notes: remove only disables runtime PM and does not depopulate children; probe does not check `of_platform_populate()` return; otherwise the runtime-PM clock sequencing is straightforward and symmetric.
