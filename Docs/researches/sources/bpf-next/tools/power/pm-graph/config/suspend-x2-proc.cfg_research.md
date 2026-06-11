# Research: sources/bpf-next/tools/power/pm-graph/config/suspend-x2-proc.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/suspend-x2-proc.cfg`
Special S3 preset for back-to-back suspend/resume tests with user-process display. Key settings are `proc: true`, `x2: true`, 1-second delays before/between/after runs, and dev/callgraph disabled. Integration role is comparative stability/performance analysis across consecutive suspend cycles. Risks: multi-phase timing is more complex to interpret, and added delays intentionally alter total elapsed behavior.
