# Research: sources/bpf-next/drivers/cpufreq/loongson2_cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/loongson2_cpufreq.c`
- Purpose: cpufreq driver for Loongson-2 processors using a clock-modulation table and an optional Loongson-specific wait routine.
- Important symbols: `nowait` module param, `loongson2_cpufreq_notifier_block`, `loongson2_cpu_wait()`, and external `loongson2_clockmod_table`/`loongson2_cpu_set_rate()`.
- Key logic: `loongson2_cpufreq_cpu_init()` populates runtime frequencies from `cpu_clock_freq`; `loongson2_cpufreq_target()` converts table `driver_data` fractions into a target kHz and calls `loongson2_cpu_set_rate()`.
- Dependencies/configuration: arch Loongson headers provide `cpu_clock_freq`, `LOONGSON_CHIPCFG`, frequency table, and rate-setting routine; notifier updates `udelay_val` after transitions.
- Integration role: registers a platform driver ID plus the cpufreq driver, and optionally replaces the architecture `cpu_wait` callback to use a chipset-specific wait mode.
- Risks: visible code depends on external table/state definitions not shown here; wait-path replacement is global and timing-sensitive; comments note 2E revisions do not support the feature.
- Study notes: most platform-specific logic is external. In this file, focus on init/registration and the custom wait implementation.
