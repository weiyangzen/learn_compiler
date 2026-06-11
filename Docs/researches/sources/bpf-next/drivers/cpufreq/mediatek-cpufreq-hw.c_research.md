# Research: sources/bpf-next/drivers/cpufreq/mediatek-cpufreq-hw.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/mediatek-cpufreq-hw.c`
- Purpose: MediaTek cpufreq driver for hardware-managed DVFS domains, with optional hybrid FDVFS control on newer variants.
- Important symbols: `struct mtk_cpufreq_domain`, `struct mtk_cpufreq_variant`, register index enum and offsets, `mtk_cpu_create_freq_table()`, `mtk_cpufreq_hw_target_index()`, and `mtk_cpufreq_hw_fast_switch()`.
- Key logic: per-policy init maps the performance-domain MMIO region, enables hardware, polls readiness bits, and builds a frequency table from the LUT. Frequency changes either write a perf-state index or, for hybrid FDVFS variants, program a separate FDVFS MMIO area per CPU.
- Dependencies/configuration: DT compatible selects base vs `mt8196` variant; performance-domain phandles determine shared cpumasks and resource index; EM power values come from hardware power table registers.
- Integration role: cpufreq backend for hardware DVFS blocks, with `register_em` support and fast switching enabled.
- Risks: resource handling mixes manual `request_mem_region()/ioremap()` with devm allocations; fast-switch path assumes LUT/index mapping stays stable; hybrid FDVFS frequency writes bypass index programming.
- Study notes: compare variant init and resource indexing first, especially the `is_hybrid_dvfs` offset adjustment. The EM callback uses register-resident power numbers rather than OPP data.
