# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_lpm_trie_map.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_lpm_trie_map.c`
- Purpose: benchmarks LPM trie lookup/update/delete/free behavior under several modes, including baseline/noop overhead and operations that require resetting map state between timed runs.
- Important symbols: CLI args `nr_entries`, `prefix_len`, `random`; setup helpers `attach_prog()`, `attach_prog_and_fill_map()`, `fill_map()`, `empty_map()`, `bench_reinit_map()`; mode selectors via `ctx.bench->bss->op`; and exported `bench_lpm_trie_*` entries.
- Dependencies/integration: uses `lpm_trie_bench.skel.h`, `lpm_trie_map.skel.h`, shared constants from `progs/lpm_trie.h`, libbpf batch map APIs, and `bpf_prog_test_run_opts()` to drive the BPF benchmark program from userspace.
- Risks/study notes: INSERT/DELETE/FREE throughput is normalized by measured in-kernel duration, not wall-clock iteration duration, because map reset/refill time is excluded. Validation does not cap `prefixlen` to the visible trie key width, and `(1UL << args.prefixlen)` becomes fragile for large values.
