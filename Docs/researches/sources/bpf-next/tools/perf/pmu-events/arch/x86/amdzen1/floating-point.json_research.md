# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/floating-point.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen1/floating-point.json`
Zen 1 FP pipeline catalog with detailed per-pipe dispatch and retired FLOP class counters. Important symbols include `fpu_pipe_assignment.*`, `fp_sched_empty`, `fp_retx87_fp_ops.*`, `fp_ret_sse_avx_ops.*`, move-elimination/scalar-optimization counters, and `fp_retired_ser_ops.*`; many are split by operation class via `UMask`. It integrates as workload-characterization support and could back manual FLOP/FP-pipeline studies even though no recommended metrics here reference most of them. Risks: many events are explicitly speculative or not suitable for MFLOPS despite FP labeling, while retired SSE/AVX FLOP events are suitable for FLOP counts. Study notes: distinguish dispatch-side “busy/assigned” counters from retire-based FLOP counters.
