# Research: sources/bpf-next/tools/perf/util/bpf_lock_contention.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_lock_contention.c`
- Purpose: user-space controller for lock contention BPF collection, filter setup, symbol/slab/cgroup enrichment, and post-processing into perf lock stats.
- Important symbols/config: global `skel`, `has_slab_iter`, `slab_hash`; helpers `check_slab_cache_iter()`, `init_numa_data()`, `account_end_timestamp()`, `lock_contention_get_name()`, `pop_owner_stack_trace()`.
- Dependencies/integration: tied to `lock_contention.bpf.c`, `lock_data.h`, machine/kernel symbol resolution, BTF, cgroup helpers, callstack filters, and perf's lock-stat RB trees.
- Risks: many feature paths are kernel/BTF dependent; uses `bpf_test_run` for metadata collection and end timestamps; some helper failures only degrade naming rather than counting, which can hide partial fidelity loss.
- Study notes: this file is mostly setup and decode logic. The hard parts are owner-stack tracking, slab iterator integration, and mapping raw BPF keys/flags back to user-facing names.
