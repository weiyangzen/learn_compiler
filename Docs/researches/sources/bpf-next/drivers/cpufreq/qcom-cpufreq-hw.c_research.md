# Research: sources/bpf-next/drivers/cpufreq/qcom-cpufreq-hw.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/qcom-cpufreq-hw.c`
- Purpose: Qualcomm hardware-managed cpufreq driver for LUT-based frequency domains (`qcom,cpufreq-hw` / `qcom,cpufreq-epss`). `struct qcom_cpufreq_soc_data` abstracts register layout differences; each domain uses `struct qcom_cpufreq_data`.
- Mechanisms: probe maps up to `MAX_FREQ_DOMAINS` MMIO regions, exposes a clock per domain, and registers a cpufreq driver. Per-policy init reads the hardware LUT (`qcom_cpufreq_hw_read_lut()`), dynamically builds OPPs/freq table, programs `reg_perf_state` on target/fast-switch, and optionally tracks LMh throttling via IRQ + delayed work, reporting thermal pressure with `arch_update_hw_pressure()`.
- Risks/study notes: `qcom_cpufreq_hw_cpu_exit()` frees both `policy->freq_table` and `data`; `data` points into the global `qcom_cpufreq.data` array allocated in probe, so this is a visible lifetime hazard, especially for shared domains. Also note the split between normal performance-state reads and throttled-frequency reads.
