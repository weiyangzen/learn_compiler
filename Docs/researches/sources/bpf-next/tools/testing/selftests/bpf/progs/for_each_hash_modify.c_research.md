# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_hash_modify.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_hash_modify.c`
Purpose: targeted regression for modifying a hash map during `bpf_for_each_map_elem()` iteration. Important symbols are `hashmap`, callback `cb()` performing delete then update on the current key, and `test_pkt_access()`; integration is helper-iteration semantics under mutation.
