# Research: sources/bpf-next/tools/memory-model/scripts/checklitmus.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/checklitmus.sh`
Thin wrapper that runs a single litmus test then judges it: `runlitmus.sh $1` followed by `judgelitmus.sh $1`. Integration role: simplest per-test execution path used by higher-level scripts. Risk: no quoting around `$1`, so paths with spaces/shell metacharacters are unsafe.
