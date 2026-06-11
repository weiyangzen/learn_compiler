# Research: sources/bpf-next/drivers/cpufreq/tegra194-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/tegra194-cpufreq.c`
Purpose: newer Tegra cpufreq driver for Tegra194/234/238 that uses BPMP-provided NDIV limits/LUTs, per-core NDIV registers or sysregs, and hardware counters to reconstruct actual instantaneous CPU speed. Important symbols: `tegra_cpufreq_soc`/`ops`, `tegra194_calculate_speed()`, `tegra194_get_speed()`, `tegra_cpufreq_bpmp_read_lut()`, `tegra194_cpufreq_store_physids()`, and the SoC-specific op tables for 194 vs 234/238. Integration/risk: depends on BPMP ABI `MRQ_CPU_NDIV_LIMITS`, per-SoC MMIO/sysreg counter sources, a workqueue for sampling, and optional OPP/ICC integration; risks include CPU topology mapping mistakes, counter wrap/instability, and fallback disabling of EMC scaling when OPP data is incomplete. Study note: this is the most layered cpufreq implementation in the set, with explicit SoC ops, firmware LUT generation, and runtime validation between “set NDIV” and “measured frequency.”
