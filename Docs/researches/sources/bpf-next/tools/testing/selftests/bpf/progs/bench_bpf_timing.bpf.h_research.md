# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bench_bpf_timing.bpf.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bench_bpf_timing.bpf.h`
Shared benchmarking header providing per-CPU sample buffers (`timing_samples`, `timing_idx`), toggles (`batch_iters`, `timing_enabled`), `bench_record_sample()`, and the `BENCH_BPF_LOOP(body, reset)` macro. It depends on BPF timing helpers plus `bpf_may_goto.h`; integration role is reusable timing scaffolding for microbench programs, with main risks being fixed-size buffer assumptions (`BENCH_NR_CPUS`, `BENCH_NR_SAMPLES`) and dependence on a visible `can_loop` symbol in macro users.
