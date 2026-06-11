# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/htab_reuse.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/htab_reuse.c`
Purpose: map-definition fixture for hash-table reuse and spin-lock consistency tests. Important symbols are `htab` with small locked values and `htab_lock_consistency` with large locked values; there are no programs, so integration is in map metadata/lifetime tests only.
