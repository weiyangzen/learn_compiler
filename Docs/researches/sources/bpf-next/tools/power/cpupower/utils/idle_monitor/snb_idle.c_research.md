# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/snb_idle.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/snb_idle.c`
Implements Intel Sandy Bridge / Ivy Bridge / Haswell-family package/core residency monitoring for `C7`, `PC2`, and `PC7`. Structure mirrors other MSR-based plugins: read counters, compare against TSC, compute percentages. Dependencies are Intel family/model detection, MSR access, and monitor ABI wiring. Integration role is the common Intel package/core idle monitor for mid-generation systems. Risks: model whitelist is explicit and easy to stale; any unsupported MSR access degrades to invalid per-CPU output.
