# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_queue_stack_map.h

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_queue_stack_map.h`
Shared implementation for queue/stack map tests. It defines `map_in`/`map_out`, pops a value into IPv4 `daddr`, then pushes the packet source address into the output map, all inside a TC program. Integration-wise this exercises push/pop helpers plus direct packet rewriting; behavior depends on the including file’s `MAP_TYPE`.
