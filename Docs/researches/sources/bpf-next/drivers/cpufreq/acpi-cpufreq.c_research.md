# Research: sources/bpf-next/drivers/cpufreq/acpi-cpufreq.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/cpufreq/acpi-cpufreq.c`
Purpose: legacy ACPI P-state cpufreq driver for x86, supporting MSR-backed and ACPI I/O-backed control, boost toggling, shared-domain coordination, fast-switching, and BIOS/performance library integration. Key symbols include `struct acpi_cpufreq_data`, per-CPU `acpi_perf_data`, low-level read/write helpers (`cpu_freq_*`, `drv_read/write()`), frequency extraction helpers, `acpi_cpufreq_target()/fast_switch()`, boost helpers, early ACPI perf init, and `acpi_cpufreq_cpu_init()/cpu_exit()`. Dependencies are broad: cpufreq core, ACPI processor performance library, x86 MSRs/features, DMI quirks, CPPC helpers for max-boost estimation, and SMP calls for coordinated transitions. Integration role: registers a platform cpufreq driver late in boot and populates cpufreq policies from ACPI `_PSS/_PCT/_PSD` data. Risks/study notes: behavior changes materially with `shared_type`, `acpi_pstate_strict`, vendor MSR model, and BIOS quirks; some state is cached (`perf->state`, `resume`) and there is deliberate fallback/override logic for buggy BIOS coordination data.
