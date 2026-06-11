# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_recursive.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fentry_recursive.c`
Purpose: dummy fentry program used as a node in recursive attachment-chain tests. It exposes only `recursive_attach()` on `SEC("fentry/XXX")`; integration is structural rather than logical.
