# Research: sources/bpf-next/drivers/devfreq/governor_passive.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/governor_passive.c`
- Passive governor: maps a child devfreq’s target rate from either a parent devfreq transition stream or CPUFreq state, using required-OPP translation when available and interpolation otherwise.
- Important symbols: `devfreq_passive_data` is expected to carry `parent`, `parent_type`, optional custom `get_target_freq`; CPUFreq mode keeps per-policy `devfreq_cpu_data` with cached opp table/min/max/current and updates on `CPUFREQ_POSTCHANGE`; devfreq-parent mode registers on `DEVFREQ_TRANSITION_NOTIFIER` and updates on PRE/POST depending on direction.
- Integration/risk notes: CPU interpolation divides by `(cpu_max - cpu_min)` without local guard, so degenerate policies would be problematic; required-OPP translation is preferred and preserves cross-domain mapping; governor is `IMMUTABLE`, so sysfs governor switching is blocked once attached.
