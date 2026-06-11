# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/queue_stack_map.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/queue_stack_map.c`
- Purpose: validates queue-map vs stack-map semantics through a TC program that pops from one map and pushes into another.
- Key symbols/config: `MAP_SIZE=32`; picks `test_queue_map.bpf.o` or `test_stack_map.bpf.o`, preloads `map_in`, then for each run checks `iph.daddr` equals expected pop order and later drains `map_out` to verify pushed `saddr * 5` values.
- Dependencies/integration: raw object loading, `network_helpers.h` packet fixture mutation, `bpf_find_map()`, queue/stack map helper behavior.
- Risks/study notes: mutates global `pkt_v4.iph.saddr` and restores it at exit; good for studying FIFO/LIFO differences in helper-backed maps.
