# Research: sources/bpf-next/tools/power/pm-graph/config/standby-callgraph.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/standby-callgraph.cfg`
Preset for standby (`S1`) testing with callgraphs enabled. Key configuration parallels the freeze/suspend callgraph profiles but changes `mode: standby`. Integration role is a high-detail diagnostic profile for shallow sleep states. Risk is the same as other callgraph presets: large artifacts and higher tracing overhead.
