# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_array_map.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_array_map.c`
Iterator over array-map elements that writes keys/values to seq output, accumulates `key_sum`/`val_sum`, mirrors values into `hashmap1`, and mutates the iterated value in-place. It exercises `iter/bpf_map_elem`, seq writes, update/lookup helpers, and verifier behavior around readonly ctx pointers.
