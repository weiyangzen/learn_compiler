# Research: sources/bpf-next/drivers/cpufreq/mvebu-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/mvebu-cpufreq.c`
- Purpose: minimal Armada XP/370 cpufreq bootstrap that registers OPPs and then instantiates generic `cpufreq-dt`.
- Important symbols: single init function `armada_xp_pmsu_cpufreq_init()`.
- Key logic: only on `marvell,armadaxp`, verifies a newer CPU clock DT binding by checking register resource presence, then for each CPU adds two OPPs at full and half clock rate and marks them shared, finally registers a `cpufreq-dt` platform device.
- Dependencies/configuration: DT compatible nodes `marvell,armadaxp` and `marvell,armada-xp-cpu-clock`, CPU clocks, OPP core.
- Integration role: compatibility shim that converts legacy Armada platforms into something `cpufreq-dt` can consume.
- Risks: only two fixed OPPs are exposed; probe exits quietly on old DTs; errors during per-CPU OPP registration abort init with partial work already done.
- Study notes: this file does not implement scaling itself; it prepares data for the generic driver.
