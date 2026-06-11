# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/floating-point.json

Source group: `group-004474-c573a2200c41`
Grouped report: `Docs/researches/groups/group-004474-c573a2200c41_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/floating-point.json`

- Purpose: defines raw floating-point-related PMU events used for FLOP accounting, vector-width attribution, and assist tracking on CLX.
- Important symbols/configuration: most arithmetic events share `EventCode 0xC7` under the `FP_ARITH_INST_RETIRED.*` family, split by scalar/128b/256b/512b and by packed/single/double. `FP_ASSIST.ANY` uses `EventCode 0xCA`, `UMask 0x1e`, `CounterMask 1`. Each event specifies usable counters (`0,1,2,3`), `UMask`, and `SampleAfterValue`.
- Dependencies: these are core PMU events and rely on the generic core counters declared in `counter.json`. `clx-metrics.json` consumes them extensively for `tma_fp_*`, `tma_info_core_flopc`, `tma_info_system_gflops`, and instruction-mix metrics.
- Integration role: this file provides the raw FP signal that perf converts into user-facing throughput/utilization metrics.
- Risks: many descriptions explicitly warn that DPP and FM(N)ADD/SUB double-count, so derived FLOP-style metrics are “operation-weighted” rather than simple instruction counts. Many events also require DAZ/FTZ in `MXCSR`, making results environment-sensitive. The `FP_ARITH_INST_RETIRED2.*BF16` entries explicitly say they are supported on Cooper Lake, not Cascade Lake, so their presence in the CLX directory is a compatibility hazard if not filtered elsewhere.
- Study notes: the file mixes “instruction class” counters (`SCALAR_*`, `VECTOR`) with “effective flop bucket” counters (`4_FLOPS`, `8_FLOPS`). Treat those as different abstractions, not interchangeable aliases.
