# Research: sources/bpf-next/drivers/cpufreq/cpufreq-dt.h

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq-dt.h`
Purpose: tiny public header for the generic DT cpufreq driver.

- Important symbols: `struct cpufreq_dt_platform_data` allows platform wrappers to request per-policy governors and install suspend/resume or intermediate-frequency callbacks; `cpufreq_dt_pdev_register()` exports helper registration.
- Dependencies: only basic types plus forward decls for `cpufreq_policy`.
- Integration role: contract used by `cpufreq-dt.c`, `cpufreq-dt-platdev.c`, and platform shims that instantiate `cpufreq-dt`.
- Risks: minimal; ABI surface is small.
- Study notes: this header is the seam that lets platform-specific init code reuse the generic driver without duplicating cpufreq logic.
