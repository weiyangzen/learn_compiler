# Research: sources/bpf-next/drivers/cpufreq/speedstep-centrino.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/speedstep-centrino.c`
Purpose: Intel Enhanced SpeedStep cpufreq driver for Pentium M / early related CPUs, with a hardcoded CPU-ID/model-name to voltage/frequency table mapping gated by `CONFIG_X86_SPEEDSTEP_CENTRINO_TABLE`. Important symbols: `cpu_ids[]`, `models[]`, `centrino_cpu_init_table()`, `extract_clock()`, `centrino_target()`, and `centrino_driver`; it programs `MSR_IA32_MISC_ENABLE`, `MSR_IA32_PERF_STATUS`, and `MSR_IA32_PERF_CTL`. Integration/risk: registers via `late_initcall`, only allows `policy->cpu == 0`, relies on exact stepping and often exact `x86_model_id` strings, and does best-effort SMP domain writes with partial rollback, so unknown steppings, transient MSR values, or stale tables are the main compatibility hazards. Study note: this is a “table-driven legacy x86 cpufreq” example where policy selection, frequency decoding, and MSR programming are all explicit in-driver rather than delegated to ACPI/firmware.
