# Research: sources/bpf-next/tools/power/cpupower/lib/cpupower.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/lib/cpupower.c`
Purpose: shared low-level libcpupower utilities for sysfs I/O, CPU online status, and topology discovery.

Important symbols/configuration: `cpupower_read_sysfs()` / `cpupower_write_sysfs()` centralize buffered sysfs access; `cpupower_is_cpu_online()` handles systems with and without `cpuX/online`; `get_cpu_topology()` reads `physical_package_id`, `core_id`, and `core_cpus_list`, then sorts/counts cores/packages.

Dependencies: `cpupower.h`, `cpupower_intern.h`, stat/access/qsort/sysconf APIs.

Integration role: common substrate used by higher-level cpufreq/cpuidle code and exposed directly for topology consumers.

Risks/study notes: `CPULIST_BUFFER` is only 5 bytes, so `core_cpus_list` can truncate on many real systems; topology counting/sorting depends on truncated strings, which can miscount cores/threads; `threads` in `struct cpupower_topology` is never populated here.
