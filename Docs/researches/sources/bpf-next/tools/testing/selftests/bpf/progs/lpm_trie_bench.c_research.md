# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie_bench.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie_bench.c`
Purpose: LPM trie operation benchmark plus map-free latency tracing. It declares `trie_map`, runtime config globals (`nr_entries`, `prefixlen`, `random`, `op`), per-op callbacks for noop/baseline/lookup/insert/update/delete, and fentry/fexit programs around `bpf_map_free_deferred` that specifically time a map named `"trie_free_map"`. Risk focus is op-specific reinitialization signaling via `LPM_BENCH_REINIT_MAP`.
