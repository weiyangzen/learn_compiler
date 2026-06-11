# Research: sources/bpf-next/include/dt-bindings/thermal/tegra234-bpmp-thermal.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/tegra234-bpmp-thermal.h`
Tegra234 BPMP thermal-zone IDs for CPU, GPU, CV engines, multiple SOC sensors, and `TJ_MAX`. Unlike Tegra186/194, this namespace starts at `0`, so generation-specific assumptions matter. Risk is compatibility: do not reuse earlier Tegra zone tables for Orin.
