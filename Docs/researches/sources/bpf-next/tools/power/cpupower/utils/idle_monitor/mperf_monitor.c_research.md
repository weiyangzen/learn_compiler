# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/mperf_monitor.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/mperf_monitor.c`
Implements the APERF/MPERF-based monitor that reports `C0`, `Cx`, and average frequency. Important logic includes `get_aperf_mperf`, `init_maxfreq_mode`, TSC-versus-sysfs max-frequency inference, optional AMD RDPRU fast path, and per-CPU scheduling via `bind_cpu`. Dependencies are MSR access, cpufreq hardware limits, CPU capability bits, and the monitor framework. Integration role is a high-value generic x86 monitor because it estimates active residency and average frequency independently of cpuidle stats. Risks: correctness depends on TSC invariance or fallback max-frequency accuracy, division by `mperf_diff` needs trusting hardware behavior, and AMD per-CPU binding affects measurement overhead.
