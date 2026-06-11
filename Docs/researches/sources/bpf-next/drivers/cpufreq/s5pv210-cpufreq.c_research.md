# Research: sources/bpf-next/drivers/cpufreq/s5pv210-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/s5pv210-cpufreq.c`
- Purpose: Samsung S5PV210 cpufreq driver that directly programs clock-controller and DMC registers, while coordinating ARM/INT regulators and DRAM refresh timing. Performance levels are `L0`..`L4`; tables include `s5pv210_freq_table`, `dvs_conf[]`, and `clkdiv_val[][]`.
- Mechanisms: probe maps clock/DMC MMIO from DT and gets `vddarm`/`vddint`. `s5pv210_target()` is a large transition routine that may reprogram dividers, switch temporarily between APLL and MPLL, adjust MFC/G3D muxes, and recompute DRAM refresh values via `s5pv210_set_refresh()`, with voltage ordered around frequency direction.
- Risks/study notes: this is hardware-sequencing-heavy code with many ordered MMIO polls and a reboot-time forced drop to `SLEEP_FREQ`. The `no_cpufreq_access` guard and direct register hacking show why the comment calls it a temporary workaround before migration to `cpufreq-dt`.
