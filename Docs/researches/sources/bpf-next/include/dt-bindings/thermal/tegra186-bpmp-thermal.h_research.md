# Research: sources/bpf-next/include/dt-bindings/thermal/tegra186-bpmp-thermal.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/tegra186-bpmp-thermal.h`
Tegra186 BPMP thermal-zone IDs (`CPU`, `GPU`, `AUX`, `PLLX`, `AO`). The file is minimal and firmware-facing: DTS or drivers identify BPMP-managed thermal zones by these integers. Risk is low, but note numbering starts at `2`, implying reserved/hidden zones below.
