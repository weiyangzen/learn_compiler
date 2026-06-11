# Research: sources/bpf-next/drivers/cpufreq/tegra186-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/tegra186-cpufreq.c`
Purpose: Tegra186 cpufreq driver that derives per-cluster frequency tables from BPMP firmware “vhint” data and programs per-core EDVD registers directly. Important symbols: `tegra186_cpufreq_cpu`, `tegra186_cpufreq_cluster`, `tegra_cpufreq_bpmp_read_lut()`, `tegra186_cpufreq_init()`, `tegra186_cpufreq_set_target()`, and optional `tegra_cpufreq_set_bw()` for OPP/interconnect scaling. Integration/risk: depends on BPMP ABI (`MRQ_CPU_VHINT`), memory-mapped EDVD registers, and optional OPPv2+ICC DT data; it cross-validates DT OPPs against firmware LUTs, but if OPP/ICC setup fails it silently downgrades to LUT-only cpufreq and disables DRAM bandwidth scaling. Study note: the probe path is firmware-centric, and the init path is where DT OPPs are reconciled with BPMP-provided safe operating points.
