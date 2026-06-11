## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/pipeline.json`
Defines Nehalem EP pipeline and execution PMU events as a JSON array of perf event descriptors. It covers arithmetic (`ARITH.*`), branch decode/execute/mispredict/retire (`BR_*`, `BPU_*`, `BACLEAR*`), clocks (`CPU_CLK_UNHALTED.*`), decode/queue/LSD behavior (`ILD_STALL.*`, `INST_*`, `LSD.*`), machine clears, RAT/resource stalls, SIMD retire classes, and uop issue/execute/retire paths.

Important schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, and tuning/control fields such as `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `SampleAfterValue`. A few entries use fixed counters instead of programmable ones (`CPU_CLK_UNHALTED.REF`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`), so the file mixes abstract event naming with hardware counter-placement constraints.

Integration role: this is architecture/model-specific input data under `tools/perf/pmu-events`, so it is effectively a declarative event catalog for Nehalem EP pipeline analysis. Dependencies are the shared JSON key conventions visible in the file and the underlying x86 PMU semantics encoded by `EventCode`/`UMask`/PEBS flags.

Risks: the file is large and repetition-heavy, so copy/paste drift is plausible. There are visible spelling/label issues (`BPU_CLEARS.EARLY` description says “Prediciton”; `BR_MISP_EXEC.DIRECT_NEAR_CALL` description says “non call branches executed” while the name says near call), and those can mislead users even if encodings are correct. Study note: the most important clusters are branch behavior, stall attribution, and uop lifecycle events; read them as families sharing one `EventCode` with different `UMask` slices.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/virtual-memory.json`
Defines Nehalem EP virtual-memory/TLB PMU events. The scope is narrow: DTLB load misses, DTLB/STLB/page-walk breakdowns, ITLB misses/flushes, large ITLB hits, and retired load/store/instruction PEBS events related to TLB misses.

Important symbols are the event families `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The file relies mainly on `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`; unlike the pipeline file it has no offcore MSR programming.

Integration role: a focused virtual-memory event subset for the same Nehalem EP PMU catalog. Dependencies are purely the shared event-schema keys and the model-specific meaning of the TLB-related encodings.

Risks are mostly interpretive: `DTLB_LOAD_MISSES.*` and `DTLB_MISSES.*` look similar but are separate families with different `EventCode` values, so tooling or users can easily conflate them. Study note: prioritize the distinction between raw miss occurrence, STLB hit, completed walk, and PEBS-retired miss attribution.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/cache.json`
Defines Nehalem EX cache, offcore-cache-response, and memory-latency-related PMU events. It starts with L1D/L1I/L2 stateful MESI events, prefetch and writeback activity, then expands into a very large matrix of `OFFCORE_RESPONSE.*` filters plus latency-threshold PEBS events and retired load locality events.

Important symbols/configuration include MESI-sliced event families (`L1D_CACHE_LD.*`, `L1D_CACHE_ST.*`, `L2_DATA_RQSTS.*`, `L2_RQSTS.*`, `L2_WRITE.*`), latency events (`LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*`), and especially `OFFCORE_RESPONSE.*` entries that require both `MSRIndex` and `MSRValue`. `Counter` restrictions matter: many L1D events are limited to `0,1`, while offcore response events are pinned to counter `2`, and latency-threshold events are pinned to counter `3`.

Integration role: this is the main Nehalem EX cache/offcore catalog. It depends on the shared pmu-events JSON schema plus hardware-specific MSR programming conventions exposed directly in the file (`MSRIndex: 0x1A6` for offcore filters, `0x3F6` for latency thresholds).

Risks are high because of scale and encoding density. The `OFFCORE_RESPONSE.*` matrix is vulnerable to silent bitmask mistakes, and counter pinning means these events cannot be freely composed. There are also human-description imperfections (`hit an previously allocated LFB`). Study note: separate the file mentally into three layers: on-core cache events, PEBS retired/load-latency events, and MSR-filtered offcore response events.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/counter.json`
A minimal capability descriptor for Nehalem EX counters. It declares a single `core` unit with `CountersNumFixed: "4"` and `CountersNumGeneric: "4"`.

Its important symbols are just the numeric capacity fields and `Unit`. This file is configuration rather than event catalog data.

Integration role: it supplies the counter inventory that contextualizes the per-event `Counter` constraints used elsewhere in the Nehalem EX directory. Risk is low, but a wrong fixed/generic count would invalidate scheduling assumptions for many events. Study note: keep it in mind when reading files that pin events to fixed counters or specific programmable counters like `2` and `3`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/floating-point.json`
Defines Nehalem EX floating-point and SIMD integer execution events. It includes x87 assist PEBS events (`FP_ASSIST.*`), computational-op families (`FP_COMP_OPS_EXE.*`), FP/MMX transition events, and SIMD integer operation categories split into 128-bit and 64-bit groups.

Important symbols are `FP_ASSIST.*`, `FP_COMP_OPS_EXE.*`, `FP_MMX_TRANS.*`, `SIMD_INT_128.*`, and `SIMD_INT_64.*`. Most events are standard `EventCode` + `UMask` pairs on counters `0-3`; only the assist events carry `PEBS`.

Integration role: a focused numeric-execution event catalog for Nehalem EX, complementing the broader pipeline retire/uop events. Dependencies are limited to the shared JSON schema and hardware interpretation of the FP/SIMD encodings.

Risks: category boundaries are semantic rather than structural, so consumers must not assume `FP_*` and `SIMD_*` events are directly comparable. Study note: this file is best read as workload characterization data, especially for distinguishing x87, MMX, SSE FP, and packed/scalar integer SIMD behavior.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/frontend.json`
Defines a very small Nehalem EX frontend/decode subset. It tracks decoded macro instructions, decoded macro fusions, and decoded two-uop instructions.

Important symbols are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`, all exposed through simple `EventCode`/`UMask` descriptors on counters `0-3`. There are no PEBS, MSR, or counter-mask complications here.

Integration role: this file isolates a few frontend-specific metrics instead of embedding them into the much larger pipeline catalog. Risk is low, but the narrow scope means it should be correlated with broader decode/uop stall data from the pipeline file rather than used alone. Study note: these are useful for decode mix characterization, not full frontend diagnosis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/memory.json`
Defines Nehalem EX DRAM- and LLC-miss-oriented offcore memory events. It is effectively a condensed specialization of the larger `OFFCORE_RESPONSE.*` space, focusing on `ANY_DRAM`, `LOCAL_DRAM`, `REMOTE_DRAM`, and `ANY_LLC_MISS` variants across request classes such as `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `DEMAND_*`, `PF_*`, and `COREWB`.

Important configuration is dominated by `EventCode: 0xB7`, `Counter: "2"`, `MSRIndex: "0x1A6"`, and distinct `MSRValue` filters. The event families encode request type in the low bits and response class in the high bits, which is visible from the repeated hex patterns.

Integration role: a memory-latency/topology subset for Nehalem EX, likely intended to make DRAM/local-vs-remote analysis easier than scanning the much larger cache file. Dependencies are the same offcore-response schema conventions seen elsewhere.

Risks: because almost every entry differs only by `EventName` and `MSRValue`, a single wrong hex constant would produce a plausible but incorrect event. Study note: the main learning pattern is the taxonomy of request classes (`DEMAND`, `PF`, `RFO`, `IFETCH`, `COREWB`) crossed with response locality (`LOCAL_DRAM`, `REMOTE_DRAM`, `ANY_LLC_MISS`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/other.json`
Defines a small miscellaneous Nehalem EX event set. It covers segment rename behavior, IO transactions, load dispatch path breakdown, partial-address aliasing, store-buffer drain stalls, snoop responses, and super-queue full stalls.

Important symbols are `ES_REG_RENAMES`, `IO_TRANSACTIONS`, `LOAD_DISPATCH.*`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN.ANY`, `SEG_RENAME_STALLS`, `SNOOP_RESPONSE.*`, and `SQ_FULL_STALL_CYCLES`. All use straightforward `EventCode`/`UMask` encoding on counters `0-3`.

Integration role: catch-all supplemental catalog for events that do not fit cleanly into cache, pipeline, frontend, or FP files. Risk is mostly semantic ambiguity: names like `LOAD_DISPATCH.RS_DELAYED` or `SB_DRAIN.ANY` need microarchitecture context not present here. Study note: this file is useful for edge-case bottlenecks and coherency/store-path debugging.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/pipeline.json`
Defines Nehalem EX pipeline/execution PMU events and is structurally almost identical to the Nehalem EP pipeline file. It covers arithmetic, branch execution and retirement, clocking, decode/LSD/queue behavior, machine clears, RAT/resource stalls, SSE retire classes, and full uop issue/execute/retire accounting.

Important configuration patterns are the same core schema fields: `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `SampleAfterValue`. Fixed counters are used for thread/reference clocks and retired instructions, while some uop events use `AnyThread` to expose core-wide behavior rather than per-thread behavior.

Integration role: main Nehalem EX execution/pipeline catalog within the perf pmu-events tree. It depends on the same shared event-schema conventions as the EP variant and pairs naturally with Nehalem EX cache/frontend/virtual-memory subsets.

Risks mirror the EP file: repetition invites copy/paste mistakes, and there are visible wording inconsistencies such as `BR_MISP_EXEC.DIRECT_NEAR_CALL` described as “non call branches executed.” Study note: if comparing EP and EX support, this file suggests strong reuse of the same event taxonomy, so differences may be in surrounding files rather than here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/virtual-memory.json`
Defines Nehalem EX virtual-memory and TLB events, matching the same scope as the Nehalem EP version: DTLB/ITLB misses, STLB hits, completed page walks, ITLB flushes, large ITLB hits, and retired PEBS TLB-miss events for instructions, loads, and stores.

Important symbols are `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The main configuration fields are `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`.

Integration role: focused Nehalem EX TLB/virtual-memory subset within the PMU event catalog. Dependencies are limited to the shared JSON event schema and the x86 PMU meaning of the encodings.

Risks are modest but mostly about overlap and interpretation: load-miss, generic-miss, and retired-miss families capture different stages of the miss pipeline. Study note: use the non-PEBS entries for raw fault/walk pressure and the PEBS-retired entries for instruction-level attribution.
