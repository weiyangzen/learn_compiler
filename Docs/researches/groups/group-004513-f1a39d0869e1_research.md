## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/cache.json`
Purpose: Panther Lake cache and broader memory-hierarchy PMU catalog for `perf`, covering L1/L2/LLC behavior, offcore requests, load/store retirement, software prefetch, lock/bus-lock activity, and some latency-threshold sampling events.

Important symbols/configuration: each record is an event descriptor keyed by `EventName`, `EventCode`, `UMask`, `Unit`, and `Counter`. Many entries add `PublicDescription`; some add `CounterMask`, `Data_LA`, `MSRIndex`, `MSRValue`, `EdgeDetect`, or `SampleAfterValue`. The file mixes `cpu_core` and `cpu_atom` encodings under the same logical topic, and sometimes under the same `EventName` with different encodings or semantics, e.g. `L2_REQUEST.ALL`, `LONGEST_LAT_CACHE.*`, `OCR.*`.

Dependencies: depends on the perf PMU-events JSON schema and on Panther Lake PMU unit distinctions. `Counter` assignments should be interpreted against `counter.json`. Offcore-response entries (`OCR.*`) depend on extra MSR programming via `MSRIndex`/`MSRValue`. `Data_LA` and PEBS-style latency events depend on precise sampling support.

Integration role: this is the main cache/memory event namespace that perf will surface for Panther Lake. It encodes both direct architectural events and aliases, letting higher-level tooling map human-readable names to unit-specific raw events.

Risks: heavy aliasing and duplication can confuse consumers. Several names are reused across `cpu_atom` and `cpu_core` with different `EventCode`/`UMask`; selecting the wrong unit would produce invalid measurements. OCR events with `0x2A,0x2B` plus response MSRs are easy to mishandle. Threshold events such as `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*` and `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` require the matching MSR threshold and often PEBS/PDIST support. Some entries omit `PublicDescription`, so semantics must come from raw fields or vendor docs rather than this file alone.

Study notes: the file is organized more by analysis domain than strict cache level. Useful clusters are `L1D*`, `L2_*`/`L2_RQSTS*`, `LONGEST_LAT_CACHE*`, `MEM_LOAD_*`/`MEM_UOPS_*`, `OCR.*`, `OFFCORE_REQUESTS*`, and `SW_PREFETCH_ACCESS*`. Distinguish occupancy-style events (`*_OUTSTANDING.*`, `L1D_PENDING.*`) from occurrence counters, and note that `SampleAfterValue` is sampling guidance, not event semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/counter.json`
Purpose: declares counter inventory per Panther Lake PMU unit.

Important symbols/configuration: three unit records are present: `cpu_atom` with `CountersNumFixed=7` and `CountersNumGeneric=8`, `cpu_core` with `4` fixed and `10` generic, and `iMC` with `0` fixed and `5` generic.

Dependencies: other Panther Lake event JSON files implicitly rely on these capacities when naming legal `Counter` slots and when perf schedules events.

Integration role: this is capability metadata rather than event data. It gives perf enough topology information to validate or schedule fixed/generic counter use per unit.

Risks: the file is small but high-impact; if unit capacities drift from hardware reality, event scheduling or validation will be wrong across the whole Panther Lake event set. `iMC` appears here even though the provided subset has no corresponding integrated-memory-controller event catalog, so this file is broader than the visible event subset.

Study notes: treat this as the normalization anchor for `Unit` and `Counter` fields elsewhere. It is especially relevant because the other files mix `cpu_atom` and `cpu_core` events with different counter ranges.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/floating-point.json`
Purpose: PMU catalog for Panther Lake floating-point execution, retirement, assists, vector-port usage, and FLOP classification.

Important symbols/configuration: key families include `ARITH.*` divider activity/occupancy, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*` per vector port, `FP_ARITH_OPS_RETIRED.*` on `cpu_core`, `FP_FLOPS_RETIRED.*` and `FP_INST_RETIRED.*` on `cpu_atom`, `FP_VINT_UOPS_EXECUTED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Width/type distinctions are encoded in names and `UMask` values, while `Unit` separates core and atom PMUs.

Dependencies: depends on the same PMU-events schema and on unit-specific encodings. Several `cpu_core` retired-FP events explicitly mention MXCSR `DAZ`/`FTZ` requirements in `PublicDescription`, so measurement correctness depends on software FP mode, not just counter programming.

Integration role: supplies perf with the floating-point namespace needed for throughput, instruction-mix, and divider/assist analysis across Panther Lake’s heterogeneous core types.

Risks: `cpu_core` and `cpu_atom` expose different abstractions for FP work, so comparing counts directly across units is unsafe. Naming overlaps such as `ARITH.FPDIV_ACTIVE` hide different raw encodings. FLOP-style events count weighted operations, while instruction-retired events count retired instructions; mixing them can produce misleading “performance” ratios. Some entries are terse placeholders, e.g. `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_OPS_RETIRED.VECTOR_128B`, which weakens self-documentation.

Study notes: separate the file into execution pressure (`FP_ARITH_DISPATCHED.*`, `FP_VINT_UOPS_EXECUTED.*`), activity/latency (`ARITH.*`, `UOPS_RETIRED.FPDIV`), and semantic workload classification (`FP_ARITH_OPS_RETIRED.*`, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`). The `cpu_core` side emphasizes operation-weighted retirement; the `cpu_atom` side emphasizes instruction class and port usage.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/frontend.json`
Purpose: PMU catalog for frontend control flow, decode paths, instruction-cache behavior, DSB/MITE/MS delivery, and frontend-retired stall attribution.

Important symbols/configuration: major groups are `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `FRONTEND_RETIRED_SOURCE.*`, `ICACHE*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `MS_DECODED.*`. This file makes heavy use of advanced qualifiers: `MSRIndex`/`MSRValue` for `FRONTEND_RETIRED.*`, `CounterMask`, `EdgeDetect`, and `Invert` for cycle/transition semantics.

Dependencies: depends on Panther Lake frontend PMU support and on perf correctly honoring precise-distribution style MSR filters for `FRONTEND_RETIRED.*`. Unit differences matter: `cpu_atom` uses simpler direct event families, while `cpu_core` exposes richer tagged-retirement and IDQ path accounting.

Integration role: it provides the raw events that underpin frontend-bound analysis, branch resteer diagnostics, I-cache/TLB miss attribution, and DSB vs MITE vs microcode-sequencer studies.

Risks: many `FRONTEND_RETIRED.*` entries share the same visible `EventCode`/`UMask` and differ only by `MSRValue`; consumers that ignore MSR programming will collapse distinct events into one. Some names repeat across units with different semantics, e.g. `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS`. `IDQ_BUBBLES.*` mixes slot-oriented and cycle-oriented meanings, so ratios need careful denominator choice.

Study notes: for `cpu_core`, the most informative split is path delivery (`IDQ.*`), starvation/bubbles (`IDQ_BUBBLES.*`), and tagged retired attribution (`FRONTEND_RETIRED.*`). For `cpu_atom`, study `BACLEARS.*`, `ICACHE.*`, and `MS_DECODED.*` together as a simpler frontend pipeline model.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/memory.json`
Purpose: PMU catalog for non-cache-generic memory behavior: load-head stalls, memory-order machine clears, PEBS load/store latency sampling, misalignment/page splits, and selected offcore DRAM/L3-miss response events.

Important symbols/configuration: main groups are `LD_HEAD.*` on `cpu_atom`, `MACHINE_CLEARS.MEMORY_ORDERING` on both units, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `MEM_TRANS_RETIRED.STORE_SAMPLE` on `cpu_core` with `Data_LA` plus `MSRIndex=0x3F6` thresholds, `MISALIGN_MEM_REF.*`, `OCR.DEMAND_*` with offcore response MSR filters, and `OFFCORE_REQUESTS*_L3_MISS_DEMAND_DATA_RD`.

Dependencies: depends on the same perf JSON schema, `counter.json` unit capacities, PEBS/PDIST support for `MEM_TRANS_RETIRED.*`, and offcore-response MSR programming for `OCR.*`. The L3-miss outstanding/request pairs are tightly related to similarly named offcore families visible in `cache.json`.

Integration role: complements `cache.json` by focusing on latency-sensitive and pathologically expensive memory behaviors rather than general hierarchy traffic.

Risks: the threshold ladder (`GT_4` through `GT_2048`) is only meaningful if the matching `MSRValue` is programmed; otherwise apparent event identity is misleading. OCR events again rely on opaque `MSRValue` filters, which are correctness-critical. `MACHINE_CLEARS.MEMORY_ORDERING` exists for both units but may not be directly comparable. `LD_HEAD.*` is atom-only, so analyses built on it do not generalize to `cpu_core`.

Study notes: read this file as three distinct mechanisms: stall attribution at the head of the load buffer (`LD_HEAD.*`), precise latency sampling (`MEM_TRANS_RETIRED.*`), and offcore source classification (`OCR.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`). The repeated thresholded events form a monotonic ladder useful for latency histograms, not separate phenomena.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/other.json`
Purpose: small catch-all PMU catalog for assists, streaming-store offcore responses, branch-target clears on atom, and uncore queue saturation.

Important symbols/configuration: includes `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `OCR.STREAMING_WR.ANY_RESPONSE` with offcore-response MSRs, `PREDICTION.BTCLEAR` on `cpu_atom`, and `XQ.FULL` on `cpu_core` with `CounterMask=1`.

Dependencies: same schema and unit model as the other Panther Lake files. `OCR.STREAMING_WR.ANY_RESPONSE` depends on `MSRIndex`/`MSRValue` programming. `XQ.FULL` conceptually connects to memory/offcore pressure events from the cache and memory files.

Integration role: provides events that do not fit cleanly into cache, frontend, FP, or memory taxonomies but still matter for perf diagnostics.

Risks: being a residual bucket, the file mixes unrelated mechanisms, so event names alone do not imply a coherent analysis domain. `ASSISTS.PAGE_FAULT` lacks `PublicDescription`, and `PREDICTION.BTCLEAR` is atom-only. `XQ.FULL` is easy to overinterpret because it signals uncore request backpressure but not root cause.

Study notes: the strongest cross-file linkage is `OCR.STREAMING_WR.ANY_RESPONSE` with the other `OCR.*` families, and `XQ.FULL` with broader offcore/memory-pressure analysis. Treat `ASSISTS.*` as exception/assist diagnostics rather than throughput counters.
