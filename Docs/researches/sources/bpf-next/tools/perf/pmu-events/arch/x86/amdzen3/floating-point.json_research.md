# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/floating-point.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen3/floating-point.json`
- Purpose: Zen 3 floating-point/SIMD PMU table covering pipeline occupancy, retired FLOPs, move elimination, serializing ops, and FP dispatch faults.
- Important symbols/config: `fpu_pipe_assignment.*`, `fp_ret_sse_avx_ops.*`, `fp_num_mov_elim_scal_op.*`, `fp_retired_ser_ops.*`, and `fp_disp_faults.*`; descriptions distinguish speculative dispatch counters from retire-based counters.
- Dependencies/integration/risks: `recommended.json` reuses `fp_disp_faults` as `sse_avx_stalls`; `fp_ret_sse_avx_ops.*` can exceed 15 counts/cycle and explicitly require MergeEvent handling, so naive raw counting can understate activity.
