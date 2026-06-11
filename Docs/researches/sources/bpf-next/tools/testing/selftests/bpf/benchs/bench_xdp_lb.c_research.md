# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_xdp_lb.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_xdp_lb.c`
- Purpose: self-validating XDP load-balancer benchmark that builds synthetic packets for many scenarios, populates maps, validates returned packets/counters, calibrates batch size, then reports timing statistics.
- Important symbols: `enum scenario_id`, `enum lru_miss_type`, `struct test_scenario`, `scenarios[]`, packet builders (`build_flow_key`, `build_l4`, `build_packet`, `build_expected_packet`), map populators (`populate_vip`, `create_per_cpu_lru_maps`, `populate_lru`, `populate_maps`), validators (`validate_counters`, `validate_scenario`), timing `ctx.timing`, and `bench_xdp_lb`.
- Dependencies/integration: uses `xdp_lb_bench.skel.h`, `xdp_lb_bench_common.h`, `bench_bpf_timing.h`, `bpf_util.h`, raw packet headers from Linux UAPI, `bpf_prog_test_run_opts()`, and several BPF maps exposed by the skeleton.
- Risks/study notes: this is more than a pure benchmark; it acts as a correctness harness before timing. It hard-fails if `bpf_num_possible_cpus() > BENCH_NR_CPUS`. Cold-LRU scenarios intentionally mutate state before validation to force exactly one miss, so setup order matters.
