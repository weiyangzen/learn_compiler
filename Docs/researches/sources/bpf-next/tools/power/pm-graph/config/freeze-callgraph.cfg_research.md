# Research: sources/bpf-next/tools/power/pm-graph/config/freeze-callgraph.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/freeze-callgraph.cfg`
Preset for freeze-mode (`S2`) capture with full callgraphs enabled. Important knobs are `mode: freeze`, `callgraph: true`, `mindev: 1`, `mincg: 1`, and `timeprec: 6`. Integration role is a high-detail diagnostic profile trading size/perf for trace fidelity. Risk is explicitly documented: output is very large.
