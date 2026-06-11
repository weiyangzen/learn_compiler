# Research: sources/bpf-next/include/dt-bindings/thermal/tegra124-soctherm.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/tegra124-soctherm.h`
Tegra124 SoCTherm binding constants, similar to Tegra114 but adding `SENSOR_NUM` and using generic `TEGRA_SOCTHERM_THROT_LEVEL_*` names. This suggests some shared driver parsing across Tegra generations. Study note: sensor namespace is SoC-local, while throttle-level namespace is shared-style.
