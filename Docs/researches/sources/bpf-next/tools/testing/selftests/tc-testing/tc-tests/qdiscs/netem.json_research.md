# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/netem.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/netem.json`
Purpose: broad coverage for `netem` option parsing, change/replace/delete operations, class visibility, and tree-level duplication restrictions. Important configuration spans delay/jitter, distribution types, corrupt/duplicate/loss/loss-state/gemodel/reorder/rate/slot options, plus hierarchical setups with `hfsc` and multi-netem trees to ensure duplicate packet emulation is restricted to one branch/tree. Integration role: this is one of the richer tc-test data sets, stressing both parser behavior and runtime constraints exposed through `tc qdisc show`/`-s`. Risks/study notes: many checks depend on exact normalized text formatting from `tc`; the duplication-restriction tests encode policy assumptions in exit code `2` and count existing netem qdiscs rather than inspecting a more explicit failure cause.
