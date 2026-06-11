# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lookup_percpu_elem.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_lookup_percpu_elem.c`
- Purpose: checks BPF-side lookup of a single CPU’s element from percpu maps and aggregation of observed values.
- Important symbols/config: initializes user buffers so CPU `i` stores value `i`, computes expected arithmetic-series sum, updates three percpu map types, triggers by `getuid`, and asserts BPF `.bss` sums match.
- Dependencies/integration: uses `test_map_lookup_percpu_elem.skel.h`, skeleton rodata for `my_pid` and `nr_cpus`, and direct map updates.
- Risks/study notes: straightforward correctness test; good minimal reference for per-CPU map value layout from userspace.
