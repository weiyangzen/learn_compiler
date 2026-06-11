# Research: sources/bpf-next/tools/power/pm-graph/config/suspend-callgraph.cfg

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/pm-graph/config/suspend-callgraph.cfg`
Suspend-to-RAM (`mem`) preset with full callgraph and `maxdepth: 5`. Important options make this the most detailed S3 profile in the visible set. Integration role is deep debugging for long or unexpected suspend paths. Risks are large trace size and higher tracing perturbation; this profile intentionally optimizes diagnosis over minimal observer effect.
