# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/inner_array_lookup.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/inner_array_lookup.c`
Purpose: validates lookup/update behavior on an inner array map manipulated by an attached BPF program. Important symbols are `inner_map1`, key `3`, and the expectation that attaching the skeleton causes later lookup to return `2` after seeding `1`. Dependencies: `inner_array_lookup.skel.h` and its attach trigger. Risks/study notes: host logic is minimal; the test’s meaning is almost entirely in the paired BPF program.
