# Research: sources/bpf-next/drivers/cpufreq/p4-clockmod.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/p4-clockmod.c`
- Purpose: cpufreq driver using Pentium 4/Xeon thermal clock modulation MSRs to approximate lower effective frequencies by duty-cycle throttling.
- Important symbols: duty-cycle enum (`DC_*`), `cpufreq_p4_setdc()`, `p4clockmod_table[]`, `has_N44_O17_errata[]`, and `stock_freq`.
- Key logic: target transitions write `MSR_IA32_THERM_CONTROL` on each sibling CPU in the policy; `cpufreq_p4_get()` infers effective frequency from the programmed duty cycle; init builds a table as fractions of `stock_freq`.
- Dependencies/configuration: Intel ACC/ACPI feature checks, speedstep helper library for nominal frequency discovery, SMT sibling masks.
- Integration role: legacy fallback driver; explicitly not auto-loadable via module table because better EST/acpi-cpufreq drivers are preferred where available.
- Risks: this is throttling, not real voltage/frequency scaling; errata force disabling low duty cycles on some CPUs; one global `stock_freq` is shared across policies.
- Study notes: read the warnings in `cpufreq_p4_get_frequency()` and the errata handling in `cpufreq_p4_cpu_init()` to understand why the driver is discouraged.
