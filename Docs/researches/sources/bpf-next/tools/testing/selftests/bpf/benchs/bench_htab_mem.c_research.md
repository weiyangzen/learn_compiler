# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_htab_mem.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_htab_mem.c`
- Purpose: benchmarks BPF hash-map memory behavior under different update/delete patterns, and reports both per-producer throughput and cgroup memory consumption.
- Important symbols: `struct htab_mem_use_case`, `use_cases[]`, CLI args (`--value-size`, `--use-case`, `--preallocated`), `htab_mem_setup()`, barrier helpers, `htab_mem_producer()`, `htab_mem_measure()`, and `bench_htab_mem`.
- Dependencies/integration: uses `htab_mem_bench.skel.h` to open/load/attach specific BPF programs by name, `cgroup_helpers.h` to isolate and inspect memory via `memory.current` / `memory.peak`, and `bpf_util.h` / libbpf map mutation APIs to tune value size, max entries, and preallocation flags before load.
- Risks/study notes: synchronization for `add_del_on_diff_cpu` depends on an even producer count and per-pair barriers. Cleanup is explicit but only on setup failure or final reporting; the benchmark is tightly coupled to expected BPF program names in the skeleton.
