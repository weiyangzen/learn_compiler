# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/floating-point.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/floating-point.json`
Zen 2 FP catalog, streamlined relative to Zen 1. Important symbols are `fpu_pipe_assignment.total*`, `fp_ret_sse_avx_ops.*`, move-elimination counters, serializing-op counters, and new `fp_disp_faults.*` families for x87/XMM/YMM fill/spill faults. It integrates as FP workload characterization support. Risks: the file mixes dispatch-side speculative activity and retire-based FLOP counts, and the blank `PublicDescription` on `mac_flops` is a metadata inconsistency to note. Study notes: Zen 2 collapses some Zen 1 detail while adding FP dispatch-fault observability.
