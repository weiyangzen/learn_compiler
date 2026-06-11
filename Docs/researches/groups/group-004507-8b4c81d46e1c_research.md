## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json`

Purpose: declarative PMU event table for Lunar Lake frontend behavior, covering branch resteers/BACLEARS, decode and DSB/MITE/MS activity, frontend-retired attribution, icache/ITLB stalls, IDQ bubbles, and microcode-sequencer entry/busy events.

Important symbols/configuration:
- Event identity is encoded by `EventName`, `EventCode`, `UMask`, and often `Unit` (`cpu_atom` vs `cpu_core`).
- Some events need extra programming via `MSRIndex`/`MSRValue` (`FRONTEND_RETIRED.*` precise-distribution style events on `cpu_core`).
- Sampling hints appear in `SampleAfterValue`; some edge/cycle-period semantics are encoded with `CounterMask`, `EdgeDetect`, and `Invert`.
- The file contains same-named events with different implementations by unit, e.g. `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS` exist in both atom/core forms.

Dependencies and integration role:
- Feeds `perf`’s x86 PMU-event database for Lunar Lake frontend counters.
- Supplies base events consumed later by derived metrics in `lnl-metrics.json`, especially `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_BUBBLES.*`, `DECODE.LCP`, and `DSB2MITE_SWITCHES.*`.

Risks:
- Name reuse across `cpu_atom` and `cpu_core` means consumers must honor `Unit`; naive flat-name lookup would be ambiguous.
- Some semantically related names differ between atom/core implementations, so cross-unit comparisons are not apples-to-apples.
- Deprecated alias `IDQ_BUBBLES.CYCLES_0_UOPS_DELIV.CORE` remains present; tooling must prefer the replacement.
- Heavy use of precise retired/frontend attribution and MSR filters increases sensitivity to correct PMU programming.

Study notes:
- The structure splits into two families: direct stall/source counters (`ICACHE_*`, `IDQ.*`, `DECODE.*`) and retired attribution counters (`FRONTEND_RETIRED.*`) used for topdown-style diagnosis.
- `cpu_core` entries lean on PDIST/retired cost-style events; `cpu_atom` entries expose slot-source style topdown subcauses directly.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/lnl-metrics.json`

Purpose: large derived-metric catalog for Lunar Lake, combining raw PMU events into user-facing ratios and hierarchies: power/C-state, SMI, Topdown levels, frontend/backend/memory breakdowns, bottleneck estimates, instruction-mix, bandwidth/latency, TLB, branch, FP/int vector, and system summaries.

Important symbols/configuration:
- Core syntax is `MetricExpr` using `perf` metric language, with raw references like `cpu_atom@EVENT@`, `cpu_core@EVENT@`, `msr@tsc@`, and synthetic terms like `duration_time`, `#num_cpus_online`, `#num_dies`.
- Grouping metadata is extensive: `MetricGroup`, `DefaultMetricgroupName`, `MetricgroupNoGroup`, and constraints such as `NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`, `NO_THRESHOLD_AND_NMI`.
- Thresholding is explicit via `MetricThreshold`; many metrics also set `ScaleUnit` to percentages.
- The file defines parallel metric universes for `cpu_atom` and `cpu_core`, often reusing `MetricName` such as `tma_backend_bound`, `tma_frontend_bound`, `tma_retiring`.

Dependencies and integration role:
- Depends on raw events from this Lunar Lake PMU directory, especially frontend and memory tables, plus MSR, power, cstate, and uncore/socket counters.
- Serves as the higher-level analysis layer that `perf stat -M` style tooling can expose; most of the repo value here is in composing raw counters into actionable interpretations.

Risks:
- Many expressions divide by counters that may be zero; only a subset is guarded with `if` or `max(0, ...)`.
- Reused `MetricName`s across `cpu_atom` and `cpu_core` imply unit-scoped resolution is mandatory.
- Deep formula chains depend on sibling metrics (`tma_*` referencing other `tma_*`), so load order and cycle-free evaluation matter.
- Some bottleneck formulas are heuristic and overlapping by design; they should not be treated as exact partitioning without respecting the comments/`PublicDescription`.
- Constraints like `NO_GROUP_EVENTS` indicate real scheduling limitations; forcing grouped collection may break accuracy or availability.

Study notes:
- The atom section is simpler and event-direct: topdown numerators are mostly `TOPDOWN_*` events normalized by `8 * CPU_CLK_UNHALTED.CORE`.
- The core section is much richer and reconstructs Intel TMA trees with multi-level drilldowns and “bottleneck” summaries.
- Frontend metrics clearly bridge from `frontend.json`: `tma_dsb_switches`, `tma_lcp`, `tma_icache_misses`, `tma_unknown_branches`, `tma_ms_switches`, etc.
- Memory/TLB metrics bridge from `memory.json` and related load/store/offcore events: `tma_dtlb_*`, `tma_l1_bound`, `tma_mem_latency`, `tma_store_bound`, and page-walk breakdowns.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/memory.json`

Purpose: raw Lunar Lake memory-side PMU events for load-head stall attribution, machine clears, sampled load/store latency triggers, misaligned/page-split accesses, offcore response filters, and outstanding L3-miss demand-read tracking.

Important symbols/configuration:
- `LD_HEAD.*` on `cpu_atom` partitions oldest-load stall cycles into `L1_MISS`, `WCB_FULL`, `ST_ADDR`, `ST_DATA`, `PGWALK`, `OTHER`, plus `_AT_RET` variants that also stall retirement.
- `MACHINE_CLEARS.MEMORY_ORDERING` exists for both `cpu_atom` and `cpu_core`; atom also has `MACHINE_CLEARS.MEMORY_ORDERING_FAST`.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` uses `Data_LA: 1` plus `MSRIndex 0x3F6`/`MSRValue` thresholds, showing PEBS-style latency sampling thresholds from 4 to 2048 cycles.
- Offcore response events (`OCR.*`) rely on `MSRIndex: 0x1a6,0x1a7` with filter `MSRValue`s; there are both `cpu_atom` and `cpu_core` variants.
- `OFFCORE_REQUESTS_OUTSTANDING.*` adds occupancy-style counters for L3-miss demand data reads.

Dependencies and integration role:
- Supplies core memory/TLB/load-latency primitives used by higher-level metrics in `lnl-metrics.json`, especially the atom memory-bound and ifetch/load/store/TLB breakdowns.
- Encodes PMU programming details that perf cannot infer from the event name alone, especially for offcore filters and PEBS latency thresholds.

Risks:
- Same event names can map to different encodings by unit (`cpu_atom` vs `cpu_core`), especially for `OCR.*` and `MACHINE_CLEARS.MEMORY_ORDERING`.
- Offcore-filter correctness depends on exact `MSRValue`; any parser or generator bug changes semantics completely.
- Thresholded latency events are cumulative-style trigger points, so comparing adjacent thresholds requires care.
- `LD_HEAD.*` descriptions imply overlapping stall causes in aggregate families (`ANY`, `ANY_AT_RET`, `L1_BOUND_AT_RET`), not mutually exclusive buckets.

Study notes:
- This file mixes two measurement styles: direct stall-cycle attribution (`LD_HEAD.*`, outstanding requests) and sampled/filtered request tracking (`MEM_TRANS_RETIRED.*`, `OCR.*`).
- `LD_HEAD.*_AT_RET` is especially important for metrics that want retirement-visible memory delay rather than just in-flight load delay.
- The offcore section distinguishes demand code, demand data, and RFO paths, plus whether the request was merely DRAM-served or explicitly an L3 miss.
