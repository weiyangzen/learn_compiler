# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_xdp_lb.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_xdp_lb.sh`
- Purpose: structured reporter for `xdp-lb` scenarios that prints a table of `p50`, `stddev`, and `p99` from machine-readable benchmark output.
- Important symbols: `RUN="sudo ./bench -q -w${WARMUP} -a xdp-lb --machine-readable"`, `group_header()`, `rval()`, `run_scenario()`, and the scenario groups.
- Dependencies/integration: sources `run_common.sh`; depends on `bench_xdp_lb.c` emitting a `RESULT ...` line with named fields like `median`, `stddev`, and `p99`.
- Risks/study notes: failures are reported as `ERR` rows instead of aborting the whole run, which is useful for sweeps but can mask partial breakage if logs are ignored.
