# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/update_map_in_htab.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/update_map_in_htab.c`
Purpose: load-time definition coverage for `HASH_OF_MAPS` with and without preallocation. Important symbols: inner array-map template `inner_map`, outer maps `outer_htab_map` and `outer_alloc_htab_map`. Dependencies/integration: no programs; this object exists to validate map definition/creation semantics. Risks/study: only visible test surface is map metadata.
