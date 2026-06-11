# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.c`
Core implementation of `cpupower monitor`. It registers available monitor plugins, parses `-l/-i/-m/-c`, optionally forks a target command, performs interval measurement, and renders a tabular per-topology result view. Important symbols are `all_monitors`, `monitors[]`, `timespec_diff_us`, `parse_monitor_param`, `list_monitors`, `fork_it`, `do_interval_measure`, and the header/result printers. Dependencies include topology APIs, monitor plugins, bitmask CPU selection, root capability checks, and global CPU info. Integration role is the main orchestrator of hardware idle/residency monitors. Risks: topology semantics are only partly generalized, output formatting assumes narrow state names, and plugin correctness is trusted rather than strongly validated.
