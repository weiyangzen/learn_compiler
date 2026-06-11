# Research: sources/bpf-next/tools/power/pm-graph/config/freeze-dev.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/freeze-dev.cfg`
Preset for freeze-mode with device/source-call visibility (`dev: true`) but no full callgraph. It keeps more moderate output volume while surfacing kernel thread and function timeline entries. Integration role is a developer-oriented middle ground between basic and full-callgraph capture. Risk: `mindev: 1` filters out short events, so some brief latency contributors will be hidden.
