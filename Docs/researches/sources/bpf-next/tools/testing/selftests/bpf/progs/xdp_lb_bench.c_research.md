# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_lb_bench.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_lb_bench.c`
- Purpose: benchmark-oriented XDP load balancer implementing VIP lookup, per-CPU LRU flow affinity, consistent-hash backend selection, tunnel encapsulation, and benchmark-loop packet mutation.
- Key symbols: Jenkins hash helpers, encapsulation routines `encap_v4/v6`, many maps (`vip_map`, `lru_mapping`, `ch_rings`, `reals`, stats arrays, control array), globals `flow_mask`, `cold_lru`, `batch_gen`, core `process_packet`, and harness `BENCH_BPF_LOOP`.
- Dependencies/integration: depends on shared definitions from `xdp_lb_bench_common.h` and timing macros from `bench_bpf_timing.bpf.h`; uses `bpf_xdp_adjust_head`, per-CPU stats, array-of-maps LRU selection, and direct header rewriting.
- Risks/study notes: performance-sensitive and stateful; subtle areas are LRU miss accounting, flood mode bypass, tunnel source derivation, and packet restoration/randomization inside the benchmark loop.
