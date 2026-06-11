# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_multi_maps.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_multi_maps.c`
Purpose: coverage for iterating different map instances through the same callback based on runtime selection. Important symbols are `arraymap`, `hashmap`, `use_array`, `data_output`, callback `check_map_elem()`, and `test_pkt_access()`; integration is a small polymorphic-use test for map iteration.
