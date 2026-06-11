# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_array_map_elem.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/for_each_array_map_elem.c`
Purpose: positive `bpf_for_each_map_elem()` tests over array and percpu-array maps. Important symbols are maps `arraymap` and `percpu_map`, callback context struct, callbacks `unused_subprog()`, `check_array_elem()`, `check_percpu_elem()`, and outputs `arraymap_output`, `cpu`, `percpu_val`; integration validates iteration, early stop, callback typing, and per-CPU value access.
