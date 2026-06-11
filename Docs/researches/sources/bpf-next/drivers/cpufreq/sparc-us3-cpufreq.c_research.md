# Research: sources/bpf-next/drivers/cpufreq/sparc-us3-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/sparc-us3-cpufreq.c`
- Purpose: UltraSPARC-III cpufreq driver using Safari config register divisors 1, 2, and 32. Like the IIe driver, it builds a small per-CPU cpufreq table at init.
- Mechanisms: reads and writes the Safari config register with ASI accesses on the target CPU, maps divisor bits to effective clock via `get_current_freq()`, and uses `smp_call_function_single()` for both reads and updates.
- Risks/study notes: this driver is much simpler than the US-IIe version because it only flips divider bits and has no SDRAM retiming logic. Main study point is the tight mapping between `SAFARI_CFG_DIV_*` bits and the cpufreq table entries.
