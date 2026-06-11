# Research: sources/bpf-next/tools/perf/pmu-events/arch/common/common/software.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/common/common/software.json`
Lists perf software events with `Unit: software`, names, descriptions, and `ConfigCode`s. Important symbols are timer clocks (`cpu-clock`, `task-clock`), fault and context-switch aliases, migration counters, alignment/emulation faults, placeholder `dummy`, `bpf-output`, and `cgroup-switches`. Dependencies are the perf software event ABI rather than hardware PMUs. Integration role is supplying non-hardware counters used directly by users and indirectly by many metric formulas. Risks are mostly semantic: these are kernel/accounting events, not PMU samples, and alias duplication can confuse naive consumers. Study note: `cpu-clock` vs `task-clock` is a core split reused in common metrics for CPU-targeted vs task-targeted analysis.
