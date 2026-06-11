# Research: sources/bpf-next/tools/perf/pmu-events/arch/common/common/tool.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/common/common/tool.json`
Defines synthetic tool-provided events such as `duration_time`, user/system time, topology counts, `slots`, SMT state, and flags like `target_cpu` or `core_wide`. Important configuration is that these are `Unit: tool` counters with fixed `ConfigCode`s, intended for expressions rather than raw hardware collection. Dependencies are perf userspace internals that populate these values during runs. Integration role is enabling metric formulas to reference time intervals, topology context, and machine execution width. Risks are analytical rather than coding: formulas using `slots`, `smt_on`, or topology counts assume perf provides accurate runtime environment data. Study note: any metric file using `duration_time`, `#slots`, or `#target_cpu` implicitly depends on this catalog.
