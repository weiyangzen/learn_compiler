# Research: sources/bpf-next/tools/memory-model/scripts/simpletest.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/simpletest.sh`
Classifier that rejects litmus tests containing locking, RCU, or SRCU primitives by grepping against a composed regex. Integration role: gate for hardware translation paths that only support “simple” tests. Risk: regex is heuristic, so unsupported constructs outside this list can slip through and supported-but-matching text could be falsely excluded.
