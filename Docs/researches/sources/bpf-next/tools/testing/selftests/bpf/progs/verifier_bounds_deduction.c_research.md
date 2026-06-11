# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bounds_deduction.c`
Purpose: focused verifier tests for deducing scalar bounds from comparisons with constants before pointer arithmetic. Important symbols: ten naked programs `deducing_bounds_from_const_*`. Dependencies/integration: mostly bare assembly, with one helper call in test 10 to destroy known bounds. Risks/study: emphasizes when constant comparisons do or do not make pointer subtraction/addition provably safe.
