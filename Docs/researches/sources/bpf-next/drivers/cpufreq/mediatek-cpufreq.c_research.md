# Research: sources/bpf-next/drivers/cpufreq/mediatek-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/mediatek-cpufreq.c`
- Purpose: software DVFS driver for MediaTek CPU clusters, coordinating clocks, regulators, OPP tables, and optional CCI dependency.
- Important symbols: `struct mtk_cpu_dvfs_info`, `mtk_cpufreq_voltage_tracking()`, `mtk_cpufreq_set_target()`, `mtk_cpufreq_opp_notifier()`, and per-SoC `mtk_cpufreq_platform_data`.
- Key logic: target changes may raise voltage first, temporarily reparent CPU clock to an intermediate clock, retune the PLL, switch back, then lower voltage. If both `proc` and `sram` rails exist, software enforces `Vsram - Vproc` spacing constraints.
- Dependencies/configuration: clocks `"cpu"` and `"intermediate"`, optional regulators `"proc"`/`"sram"`, OPP tables from DT, optional `mediatek,cci` phandle and device-link readiness, machine-compatible table used to spawn a synthetic platform device.
- Integration role: standard cpufreq/OPP-backed DVFS driver with cooling-device and energy-model support, one `mtk_cpu_dvfs_info` per OPP-sharing CPU cluster.
- Risks: complex rollback/error handling around voltage and clock transitions; global list of DVFS domains; OPP notifier may trigger policy retargeting while regulator state is mutable.
- Study notes: the heart is `mtk_cpufreq_set_target()`. Read it together with `mtk_cpufreq_voltage_tracking()` and the OPP notifier to understand steady-state vs reactive voltage changes.
