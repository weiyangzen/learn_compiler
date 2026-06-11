# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr_race.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_kptr_race.c`
- Purpose: regression tests for leaked references/races when maps containing kptrs are freed (`htab`, `percpu_htab`, and sock local-storage map cases).
- Important symbols/config: `get_map_id()` extracts runtime map IDs; `read_refs()` uses a BPF program to read total refs; each test creates a “watcher” skeleton attaching fentry/fexit probes (`map_put`, `htab_map_free`, `sk_map_free`) to detect when the target map is freed, then asserts refcount is `2`.
- Dependencies/integration: uses `map_kptr_race.skel.h`, packet test runs or live socket traffic, and `kern_sync_rcu()` to drive deferred cleanup.
- Risks/study notes: race-oriented and asynchronous; the watcher pattern is the main study point here, not the specific packet/socket triggers.
