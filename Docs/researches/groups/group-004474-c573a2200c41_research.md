## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/clx-metrics.json`

- Purpose: a large derived-metric catalog for Cascade Lake Xeon in perf, spanning simple rates (`cpi`, `cpu_operating_frequency`), power/uncore/IO/NUMA bandwidth, TSX, and a deep Intel Topdown/TMA hierarchy (`tma_*`).
- Important symbols/configuration: each entry is declarative, mainly `MetricName`, `MetricExpr`, optional `MetricGroup`, `ScaleUnit`, `MetricThreshold`, and descriptions. `MetricExpr` uses perf’s metric DSL features heavily: event references, escaped PMU selectors (`cha@...@`, `msr@...@`), pseudo-variables (`#SMT_on`, `#has_pmem`, `#num_packages`, `#SYSTEM_TSC_FREQ`), and functions/operators such as `if`, `min`, `max`, `has_event`, `source_count`.
- Dependencies: most formulas depend on base core, MSR, and uncore PMU events defined elsewhere in the x86 pmu-events tree, including front-end and FP events visible in this work item. Many TMA metrics are chained: higher-level nodes like `tma_backend_bound` feed lower-level estimates such as `tma_memory_bound`, `tma_l3_hit_latency`, `tma_bottleneck_*`.
- Integration role: this is the architecture-specific “semantic layer” that turns raw CLX PMU counts into user-facing perf metrics, grouping them into reporting domains like `Power`, `SoC`, `Frontend`, `MemoryTLB`, `TopdownL*`, `transaction`, and `smi`.
- Risks: formulas are extremely interdependent, so a missing or unsupported base event can invalidate multiple derived metrics; some expressions are hardware-feature-conditional (`#has_pmem`) but many others assume event availability. Long ratio chains are sensitive to multiplexing and zero denominators; some guards exist, but not uniformly. Several metrics are heuristic estimates rather than exact measurements, especially `tma_*` stall attribution.
- Study notes: read this file in layers. First isolate “leaf” infrastructure metrics (`tma_info_*`, bandwidth, CPI, residency), then L1/L2/L3/TLB nodes, then bottleneck rollups. The `MetricGroup` tags encode intended navigation paths in perf’s Topdown views.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/counter.json`

- Purpose: declares per-PMU-unit counter capacity for Cascade Lake Xeon.
- Important symbols/configuration: each object names a `Unit` and exposes `CountersNumFixed` plus `CountersNumGeneric`. Units listed here are `core`, `CHA`, `IIO`, `IRP`, `UPI`, `M2M`, `iMC`, `M3UPI`, `PCU`, and `UBOX`.
- Dependencies: this data is consumed by perf’s event scheduling/grouping logic so it knows how many events can be collected simultaneously on each PMU domain.
- Integration role: it is the hardware-resource constraint companion to the event/metric JSON files. The rest of the CLX event catalog can only be scheduled correctly if these per-unit limits are accurate.
- Risks: wrong counts would cause invalid grouping assumptions, failed event sets, or misleading multiplexed results. Uncore-heavy metrics in `clx-metrics.json` are especially sensitive because several units only expose 2-4 generic counters.
- Study notes: `core` has `3` fixed and `4` generic counters; most uncore units have no fixed counters. `iMC` and `UBOX` are the only listed uncore units with a fixed counter.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/floating-point.json`

- Purpose: defines raw floating-point-related PMU events used for FLOP accounting, vector-width attribution, and assist tracking on CLX.
- Important symbols/configuration: most arithmetic events share `EventCode 0xC7` under the `FP_ARITH_INST_RETIRED.*` family, split by scalar/128b/256b/512b and by packed/single/double. `FP_ASSIST.ANY` uses `EventCode 0xCA`, `UMask 0x1e`, `CounterMask 1`. Each event specifies usable counters (`0,1,2,3`), `UMask`, and `SampleAfterValue`.
- Dependencies: these are core PMU events and rely on the generic core counters declared in `counter.json`. `clx-metrics.json` consumes them extensively for `tma_fp_*`, `tma_info_core_flopc`, `tma_info_system_gflops`, and instruction-mix metrics.
- Integration role: this file provides the raw FP signal that perf converts into user-facing throughput/utilization metrics.
- Risks: many descriptions explicitly warn that DPP and FM(N)ADD/SUB double-count, so derived FLOP-style metrics are “operation-weighted” rather than simple instruction counts. Many events also require DAZ/FTZ in `MXCSR`, making results environment-sensitive. The `FP_ARITH_INST_RETIRED2.*BF16` entries explicitly say they are supported on Cooper Lake, not Cascade Lake, so their presence in the CLX directory is a compatibility hazard if not filtered elsewhere.
- Study notes: the file mixes “instruction class” counters (`SCALAR_*`, `VECTOR`) with “effective flop bucket” counters (`4_FLOPS`, `8_FLOPS`). Treat those as different abstractions, not interchangeable aliases.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/frontend.json`

- Purpose: defines front-end/fetch/decode PMU events for branch resteers, decode-path switching, I-cache/iTLB misses, microcode-sequencer delivery, and front-end starvation.
- Important symbols/configuration: major families are `BACLEARS.*`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. Several events use advanced programming fields such as `MSRIndex`, `MSRValue`, `PEBS`, `CounterMask`, `EdgeDetect`, and `Invert`.
- Dependencies: these are core PMU events scheduled on counters `0-3`; the `FRONTEND_RETIRED.*` family additionally depends on precise MSR configuration and PEBS support. Many `clx-metrics.json` TMA nodes directly reference these symbols, especially `tma_fetch_latency`, `tma_dsb`, `tma_mite`, `tma_branch_resteers`, `tma_icache_misses`, `tma_itlb_misses`, and DSB/MS switch cost metrics.
- Integration role: this file is the raw event substrate for CLX front-end Topdown analysis. It supplies both direct stall-like counters and retired-instruction classifiers used to reconstruct front-end bottlenecks.
- Risks: aliases can obscure semantics (`DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_TAG.STALLS` vs `ICACHE_64B.IFTAG_STALL`, `IDQ.DSB_CYCLES_OK` vs `IDQ.ALL_DSB_CYCLES_4_UOPS`). `FRONTEND_RETIRED.LATENCY_GE_*` counts retired instructions observed after starvation intervals, not the stall cycles themselves, so misuse in downstream formulas would be easy. `EdgeDetect`, `Invert`, and `CounterMask` materially change meaning and must not be dropped by tooling.
- Study notes: the cleanest mental model is by pipeline stage: branch prediction (`BACLEARS`), decode path selection (`DSB2MITE_SWITCHES`, `IDQ.MITE_*`, `IDQ.DSB_*`, `IDQ.MS_*`), cache/TLB fetch (`ICACHE_*`, `FRONTEND_RETIRED.*MISS`), then delivery shortfall (`IDQ_UOPS_NOT_DELIVERED.*`).
