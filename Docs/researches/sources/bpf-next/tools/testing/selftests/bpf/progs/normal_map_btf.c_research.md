# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/normal_map_btf.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/normal_map_btf.c`
Purpose: exercise intrusive BPF list support inside a normal array map value with BTF-described `__contains` metadata. `array` stores `map_value { head, lock }`; `add_to_list_in_array()` allocates `node_data`, pushes it under the map value lock, and gates execution by `pid`/`done`. Dependencies are `bpf_experimental.h` object allocation/list APIs; risk is the single-entry map and one-shot global flag keep it strictly test-scoped.
