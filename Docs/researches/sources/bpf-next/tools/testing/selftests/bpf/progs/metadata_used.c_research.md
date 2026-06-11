# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/metadata_used.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/metadata_used.c`
Purpose: same setup as `metadata_unused.c`, but `prog()` references `bpf_metadata_b` in its return expression. Study note: this pair isolates “referenced vs unreferenced metadata” behavior cleanly.
