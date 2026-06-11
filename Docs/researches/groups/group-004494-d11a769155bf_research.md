## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/virtual-memory.json`
Purpose: declarative PMU event table for Ice Lake virtual-memory/TLB behavior used by `perf` PMU event lookup. It maps event names to raw encodings and short/public descriptions.

Important symbols/configuration:
- Event families are grouped by `EventCode`: `0x08` for `DTLB_LOAD_MISSES.*`, `0x49` for `DTLB_STORE_MISSES.*`, `0x85` for `ITLB_MISSES.*`, `0xBD` for `TLB_FLUSH.*`.
- Encodings are defined with `UMask`; some variants also use `CounterMask: "1"` for cycle-qualified “*_WALK_ACTIVE” forms.
- All visible entries target generic core counters `0,1,2,3`.
- `SampleAfterValue` is consistently present and likely feeds default sampling periods for perf-generated aliases.

Dependencies:
- Consumed by the perf PMU-events JSON parser/generator; schema dependencies visible here are field names such as `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`.
- Architecture dependency is explicit in the path: Ice Lake x86 core PMU semantics.

Integration role:
- Supplies high-level aliases for TLB miss, page-walk, and flush observability so users do not need raw event encodings.
- Separates load/store/instruction translation behavior and page-size-specific completed walks (`1G`, `2M_4M`, `4K`).

Risks:
- `WALK_ACTIVE` and `WALK_PENDING` share the same `EventCode`/`UMask` within each family, differentiated only by `CounterMask` presence on `WALK_ACTIVE`; tooling must preserve that distinction.
- Coverage is intentionally partial: e.g. only visible flush aliases are `DTLB_THREAD` and `STLB_ANY`.
- Semantics are CPU-model-specific; copying these encodings to other x86 models would be unsafe.

Study notes:
- Read this as a raw-to-friendly translation layer, not executable logic.
- Useful patterns: page-walk completion can be decomposed by page size, while “active/pending” expose latency pressure rather than event counts.
- For perf analysis, `STLB_HIT` vs `WALK_COMPLETED` separates second-level TLB rescue from full page-table walk cost.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/cache.json`
Purpose: large Ice Lake Xeon cache/memory hierarchy event catalog for perf, covering snoops, L1/L2/L3 behavior, retired memory instructions, offcore responses, offcore requests, and software prefetch activity.

Important symbols/configuration:
- Core cache events use conventional fields: `EventCode`, `UMask`, optional `CounterMask`, `EdgeDetect`, `Data_LA`, `Deprecated`.
- Offcore-response (`OCR.*`) events are the most configuration-heavy: they pair `EventCode: "0xB7, 0xBB"` with `MSRIndex: "0x1a6,0x1a7"` and event-specific `MSRValue` filters. These are ABI/tooling-relevant because they require extra MSR programming beyond basic event select/umask.
- Counter availability differs by event class: many core events use counters `0..3`; `LONGEST_LAT_CACHE.*`, `MEM_*`, and `FRONTEND_RETIRED`-style families here allow `0..7`.
- Deprecated aliases are explicit, e.g. `MEM_LOAD_L3_HIT_RETIRED.XSNP_HIT` and `.XSNP_HITM`.

Dependencies:
- Parsed by perf’s PMU-events infrastructure and ultimately emitted as model-specific aliases.
- Depends on x86 offcore-response MSR programming support for `OCR.*`.
- Relies on CPU-specific semantics such as SNC, PMM/Optane tiers, snoop forwarding states, and `Data_LA` load-latency/address capabilities.

Integration role:
- This file is the main cache/memory observability surface for `icelakex`, spanning:
  - coherence/snoop responses (`CORE_SNOOP_RESPONSE.*`)
  - L1/L2 occupancy, fills, replacements, stalls (`L1D_*`, `L2_*`)
  - LLC reference/miss summaries (`LONGEST_LAT_CACHE.*`)
  - retired memory-source attribution (`MEM_LOAD_*`, `MEM_INST_*`, `MEM_LOAD_MISC_*`)
  - detailed offcore source filtering (`OCR.*`)
  - request volume and outstanding-latency denominators (`OFFCORE_REQUESTS*`)
  - lock/prefetch execution events (`SQ_MISC.*`, `SW_PREFETCH_ACCESS.*`)

Risks:
- `OCR.*` events are easy to misuse because correctness depends on multi-register programming; losing `MSRIndex/MSRValue` would silently change meaning.
- Some descriptions distinguish socket-local, remote, SNC-local, SNC-distant, PMM, DRAM, and snoop-forward cases; these categories are overlapping enough that naïve aggregation may double-count conceptual buckets.
- Deprecated entries remain present for compatibility; downstream tooling should prefer the replacement names.
- Mixed counter ranges imply scheduling constraints when users combine events.
- `Data_LA: "1"` marks events with extra PEBS/load-address implications; tooling that ignores this may under-document constraints.

Study notes:
- Best studied in clusters rather than linearly: `L1D/L2`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_*`, `OCR.*`, `OFFCORE_REQUESTS*`.
- `OFFCORE_REQUESTS_OUTSTANDING.*` plus request-count events are the visible ingredients for average uncore latency calculations.
- `OCR.READS_TO_CORE.*` is a broad aggregate family; `OCR.DEMAND_DATA_RD.*` and `OCR.DEMAND_RFO.*` are narrower slices.
- PMM/Optane-aware aliases make this file materially different from older Intel server PMU tables.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/counter.json`
Purpose: describes counter inventory per PMU unit for Ice Lake Xeon, giving perf the hardware capacity metadata needed for scheduling and validation.

Important symbols/configuration:
- Each object names a `Unit` and declares `CountersNumFixed` and `CountersNumGeneric`.
- Visible units include `core`, `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `UPI`, `M2PCIe`, `M3UPI`, `PCU`, `UBOX`.
- `core` exposes `4` fixed and `8` generic counters; uncore units are mostly generic-only, except `iMC` and `UBOX` each show one fixed counter.

Dependencies:
- Consumed by perf’s PMU-events metadata path rather than by runtime counting logic directly.
- Tied to uncore PMU naming conventions exposed by kernel/perf for these units.

Integration role:
- Complements event-definition JSONs by telling tooling how many counters can be scheduled per unit.
- Especially relevant for uncore collection where unit namespaces differ from core PMU events.

Risks:
- Type consistency is imperfect: most numeric values are strings, but `UBOX.CountersNumFixed` is an unquoted number `1`. A tolerant JSON consumer is fine, but schema code expecting uniform string types may break.
- This file gives counts only, not constraints such as shared boxes, instance counts, or pairing rules.

Study notes:
- Treat this as capacity metadata, not an event list.
- It is the quickest place to see that `icelakex` differs from client parts by exposing many uncore PMU domains.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/floating-point.json`
Purpose: declarative FP PMU event catalog for Ice Lake Xeon, mostly covering retired floating-point arithmetic width/type breakdowns plus FP assists.

Important symbols/configuration:
- `ASSISTS.FP` (`EventCode 0xc1`, `UMask 0x2`) counts microcode FP assists.
- `FP_ARITH_INST_RETIRED.*` uses one event code (`0xc7`) with many `UMask` slices for scalar/vector, precision, and width-specific accounting.
- All visible events are available on counters `0..7`, indicating broader scheduling flexibility than many cache/TLB events.
- Descriptions explicitly encode flop-equivalence semantics, including special handling where DPP and FMA/FNMA-style instructions count twice.

Dependencies:
- Consumed by perf PMU-events tooling as model-specific aliases.
- Semantics depend on MXCSR state: many descriptions state DAZ/FTZ must be set for reliable usage.

Integration role:
- Provides the floating-point performance vocabulary for this model: scalar vs vector, 128/256/512-bit width, single vs double precision, and aggregate flop buckets like `4_FLOPS`, `8_FLOPS`, `VECTOR`.

Risks:
- These are not simple instruction counters; several entries count computational operations per element and double-count some instruction forms. Misreading them as raw retired-instruction counts will distort analysis.
- Requirements around DAZ/FTZ are only documented in descriptions, not encoded structurally, so users/tools must know the caveat externally.
- Aggregate aliases (`SCALAR`, `VECTOR`, `4_FLOPS`, `8_FLOPS`) overlap with narrower aliases and are not additive-safe.

Study notes:
- The file is best read as a taxonomy of FP throughput views rather than mutually exclusive counters.
- Width/precision-specific aliases are useful for vectorization studies; `ASSISTS.FP` is the outlier for exceptional slow-path behavior.
- `VECTOR` (`UMask 0xfc`) is a broad rollup across packed forms.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/frontend.json`
Purpose: Ice Lake Xeon front-end PMU event table for perf, covering branch resteers, decode path switches, instruction-cache stalls, DSB/MITE/MS delivery, and retire-side attribution of front-end starvation.

Important symbols/configuration:
- Basic frontend pipeline events include `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `ICACHE_*`, `IDQ.*`, `IDQ_UOPS_NOT_DELIVERED.*`.
- `FRONTEND_RETIRED.*` is a special family using `EventCode 0xc6`, `UMask 0x1`, and per-alias `MSRIndex: "0x3F7"` / `MSRValue` filters to select miss class or latency threshold.
- Several aliases are explicitly marked as the same hardware event under alternate names, e.g. `DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_DATA.STALLS` vs `ICACHE_16B.IFDATA_STALL`, `ICACHE_TAG.STALLS` vs `ICACHE_64B.IFTAG_STALL`.
- Counter ranges differ: many delivery/stall events use `0..3`, while `FRONTEND_RETIRED.*` and `IDQ_UOPS_NOT_DELIVERED.*` use `0..7`.

Dependencies:
- Parsed by perf PMU event tooling.
- `FRONTEND_RETIRED.*` depends on extra MSR filter programming similar to offcore-response events, but via `MSR 0x3F7`.
- Semantics depend on Intel front-end structures: DSB, MITE, MS, IDQ, RAT-visible bubble slots.

Integration role:
- Supplies both cause-side and effect-side views of front-end problems:
  - cause-side: cache/tag misses, branch resteers, DSB/MITE transitions
  - delivery-side: `IDQ.*` and `IDQ_UOPS_NOT_DELIVERED.*`
  - retire-side attribution: `FRONTEND_RETIRED.*` miss classes and latency-threshold buckets

Risks:
- Alias duplication can confuse downstream consumers if they assume unique encodings imply unique meanings.
- `FRONTEND_RETIRED.LATENCY_GE_*` buckets are thresholded filters, not disjoint histogram bins; larger thresholds are subsets of smaller ones.
- Mixed counter domains and MSR-programmed filters add scheduling complexity.
- Some descriptions rely on nuanced conditions like “not interrupted by a back-end stall,” so they should not be interpreted as pure front-end cycle totals.

Study notes:
- The most informative split is between fetch-source delivery (`IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`) and retire-attributed starvation (`FRONTEND_RETIRED.*`).
- `IDQ_UOPS_NOT_DELIVERED.CORE` is a deficit-style metric, while `CYCLES_FE_WAS_OK` uses `Invert: "1"` to encode the opposite condition.
- The latency-threshold family provides a ready-made way to study severity of front-end starvation without raw post-processing.
