# Research: sources/bpf-next/tools/power/pm-graph/config/standby.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/standby.cfg`
Baseline standby preset. It keeps minimal tracing and is suitable for normal S1 timeline capture. Integration role is the low-overhead default for standby analysis. Risk: with `mindev: 0.001`, extremely short events may still be omitted from practical visual interpretation even if not filtered hard.
