## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-memory.json`
- Purpose: large Emerald Rapids uncore memory event table for `perf`, spanning multiple PMU units in one file: `M2HBM`, `MCHBM`, and `iMC`. It exposes package-scoped aliases for HBM mesh/egress/ingress behavior, HBM controller activity, DRAM/iMC queues, PMM/2LM state, scoreboard activity, and power-related memory controller states.
- Important symbols/configuration: each record is keyed by `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, and usually `PerPkg: "1"`. Many entries are marked `Experimental: "1"`. Some families are highly structured: `UNC_M2HBM_DIRECTORY_*`, `UNC_M2HBM_IMC_READS/WRITES.*`, `UNC_M2HBM_PREFCAM_*`, `UNC_MCHBM_*` for HBM command/queue metrics, and `UNC_M_*` / `UNC_M_PMM_*` / `UNC_M_SB_*` for DDR/PMM/2LM and scoreboard behavior.
- Dependencies: relies on perf’s PMU-events JSON schema and on matching kernel/hardware support for the listed units and raw encodings. Some entries use extra fields such as `FCMask`, `PortMask`, and rich `PublicDescription`; consumers must preserve those fields when generating aliases.
- Integration role: this is the architecture-specific catalog that lets `perf stat`/metric tooling present human-readable memory/uncore events instead of requiring raw event programming. Because it mixes several units, it likely feeds multiple PMU namespaces from one source file.
- Risks: visible duplication/alias overlap is high (`CH0.ALL` vs `CH0_ALL`, `RxC_AD.INSERTS` vs `RxC_AD_INSERTS`, similar TxC/BL forms), so downstream tooling may expose redundant names. Several entries omit `UMask` or other selectors while siblings include them (`...CH0_FROM_TGR`, `...NI`, `...NI_MISS`, some occupancy events), which is a maintenance hazard if raw encoding is expected to be fully explicit. Hex/style casing is inconsistent (`0x1A` vs `0x1a`), and many descriptions are typo-prone, suggesting the file is vendor-imported and should be validated rather than edited casually.
- Study notes: read it by family, not linearly. First separate by `Unit`, then study queue/occupancy/inserts pairs, then state-transition groups (`DIRECT2*`, directory hit/miss/update, scoreboard, PMM/2LM). The repeated “hit/miss/occupancy/inserts” patterns make it easier to understand intended measurements than the long flat list.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-power.json`
- Purpose: Emerald Rapids PCU/uncore power-management event catalog for `perf`, focused on package power state residency, frequency limits/transitions, throttling, voltage regulator heat, and power delivery phase shedding.
- Important symbols/configuration: all events use `Unit: "PCU"` and `PerPkg: "1"`, with `Counter` mostly `0,1,2,3` except `UNC_P_PMAX_THROTTLED_CYCLES` fixed to counter `0`. Core families are `UNC_P_PKG_RESIDENCY_*`, `UNC_P_POWER_STATE_OCCUPANCY_CORES_*`, `UNC_P_FREQ_*`, `UNC_P_PROCHOT_*`, `UNC_P_FIVR_PS_*`, and `UNC_P_*TRANSITION*`.
- Dependencies: depends on a PCU PMU being exposed by the platform/kernel and on perf honoring package-scoped uncore events from the JSON schema.
- Integration role: complements the uncore memory tables by giving power/thermal context for observed memory or execution behavior, especially throttling, package C-state residency, and frequency clipping.
- Risks: many entries are marked `Experimental`, so user-facing stability may vary. The file mixes residency counters, occupancy counters, and “cycles limited by X” counters that look similar but have different semantics; consumers can misinterpret occupancy as simple event counts.
- Study notes: treat it as three groups: residency/occupancy (`PKG_RESIDENCY`, `POWER_STATE_OCCUPANCY`), frequency limiting/transition causes (`FREQ_*`, `PROCHOT`, `VR_HOT`), and regulator/power-delivery behavior (`FIVR_PS_*`, memory phase shedding).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/virtual-memory.json`
- Purpose: Emerald Rapids core virtual-memory PMU aliases for TLB miss behavior and hardware page walks for load, store, and instruction fetch paths.
- Important symbols/configuration: three event groups share the same pattern: `DTLB_LOAD_MISSES.*` on `EventCode 0x12`, `DTLB_STORE_MISSES.*` on `0x13`, and `ITLB_MISSES.*` on `0x11`. Common submodes are `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, page-size-specific `WALK_COMPLETED_*`, and `WALK_PENDING`. `CounterMask: "1"` is used only on `WALK_ACTIVE` variants to force cycle-style counting semantics. All entries carry `SampleAfterValue`.
- Dependencies: standard core PMU JSON schema only; no uncore units or MSR programming extras are present.
- Integration role: gives perf symbolic names for TLB/page-walk cost attribution, complementing cache/memory events when investigating latency due to translation misses.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` share the same `EventCode`/`UMask` in each family, so semantics depend on perf’s treatment of counter masks/derived meaning; readers must not assume they are interchangeable. Only ITLB page-size breakdown includes `2M_4M` and `4K`, not `1G`, unlike DTLB load/store groups.
- Study notes: the file is intentionally symmetrical. Compare load/store/ITLB sections side by side to understand which dimensions Intel exposes uniformly and which differ by access type.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/cache.json`
- Purpose: Goldmont cache/memory hierarchy PMU alias table, covering L1/L2 behavior, offcore response classification, precise retired memory-load provenance, and queue/backpressure indicators.
- Important symbols/configuration: simple core events include `LONGEST_LAT_CACHE.{REFERENCE,MISS}`, `DL1.DIRTY_EVICTION`, `CORE_REJECT_L2Q.ALL`, `L2_REJECT_XQ.ALL`, and retired-memory PEBS events under `MEM_LOAD_UOPS_RETIRED.*` / `MEM_UOPS_RETIRED.*`. The biggest feature is the `OFFCORE_RESPONSE.*` family on `EventCode 0xB7`, which pairs `MSRIndex: "0x1a6,0x1a7"` (or `0x1a6`) with explicit `MSRValue` request/response filters.
- Dependencies: depends on perf supporting offcore-response event synthesis from JSON fields, including auxiliary MSR programming. PEBS-capable events also depend on precise sampling support (`PEBS: "2"`, `Data_LA: "1"`).
- Integration role: this is the main Goldmont cache hierarchy description file and likely the source for most memory-latency and coherence analysis in perf on that microarchitecture.
- Risks: the offcore section is dense and encoding-heavy; incorrect edits to `MSRValue` silently change request/response matching. Some events are duplicated for both offcore MSRs by design, while a few use only `0x1a6`; tooling must respect that distinction. The file mixes demand, prefetch, code, RFO, streaming-store, and outstanding-cycle semantics under the same `OFFCORE_RESPONSE` umbrella, so name parsing matters.
- Study notes: split the file into four layers: cache hit/miss summaries, precise retired load/store provenance, generic `OFFCORE_RESPONSE`, and filtered offcore subevents. The `MSRValue` patterns are the most ABI-sensitive content here.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/counter.json`
- Purpose: minimal PMU topology descriptor for Goldmont core counters.
- Important symbols/configuration: `Unit: "core"`, `CountersNumFixed: "3"`, `CountersNumGeneric: "4"`.
- Dependencies: consumed by perf’s event tables/build logic to know available counter resources for this PMU.
- Integration role: this file is configuration, not event taxonomy; it anchors scheduling/availability assumptions for the rest of the Goldmont event JSON set.
- Risks: tiny but critical. Any mismatch with real hardware would affect counter multiplexing or event validation across all Goldmont aliases.
- Study notes: use it as the quick sanity check for how many fixed/generic counters Goldmont exposes before analyzing any event-placement constraints.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/floating-point.json`
- Purpose: Goldmont floating-point PMU alias table, focused on divide-unit occupancy, FP assists, and retired FP divide uops.
- Important symbols/configuration: `CYCLES_DIV_BUSY.FPDIV` (`0xCD`) is a busy-cycle counter, `MACHINE_CLEARS.FP_ASSIST` (`0xC3`) captures pipeline clears caused by FP assists, and `UOPS_RETIRED.FPDIV` (`0xC2`) is PEBS-capable (`PEBS: "2"`).
- Dependencies: standard core PMU support plus PEBS for the retired divide event.
- Integration role: narrow supplemental file for FP-path diagnosis; especially useful when distinguishing long-latency divide pressure from exceptional/assist-driven stalls.
- Risks: the file is intentionally small, so it does not provide broader SIMD/FP throughput coverage; users may overread it as “all FP events.” `MACHINE_CLEARS.FP_ASSIST` is disruptive-pipeline behavior, not raw FP instruction volume.
- Study notes: combine the three events conceptually as cause/effect: divide demand (`UOPS_RETIRED.FPDIV`), divider occupancy (`CYCLES_DIV_BUSY.FPDIV`), and exceptional slow-path recovery (`MACHINE_CLEARS.FP_ASSIST`).

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/frontend.json`
- Purpose: Goldmont front-end PMU aliases for branch address clears, decode restrictions, I-cache references/hits/misses, and microcode sequencer entry.
- Important symbols/configuration: `BACLEARS.*` all share `EventCode 0xE6` with subtype `UMask`s; `DECODE_RESTRICTION.PREDECODE_WRONG` captures predecode length prediction failures; `ICACHE.{ACCESSES,HIT,MISSES}` are all on `0x80`; `MS_DECODED.MS_ENTRY` counts microcode sequencer starts.
- Dependencies: standard core PMU JSON schema only.
- Integration role: frontend-focused complement to cache/other files, providing visibility into fetch/decode quality and pathological paths such as microcoded flows.
- Risks: the I-cache events explicitly count differently than Silvermont-based processors, so cross-microarchitecture comparisons are unsafe without normalization. `MS_DECODED.MS_ENTRY` counts starts, not microcode uops, which is easy to misread.
- Study notes: this file pairs naturally with Goldmont `other.json`: frontend.json identifies fetch/decode causes, while other.json provides aggregate fetch-stall symptoms.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/memory.json`
- Purpose: compact Goldmont memory-path exception table for memory-ordering machine clears and retired page-split accesses.
- Important symbols/configuration: `MACHINE_CLEARS.MEMORY_ORDERING` uses `EventCode 0xC3`, while `MISALIGN_MEM_REF.{LOAD_PAGE_SPLIT,STORE_PAGE_SPLIT}` share `EventCode 0x13` and are PEBS-capable.
- Dependencies: standard core PMU support plus PEBS for page-split sampling.
- Integration role: adds niche but high-value diagnostics for correctness/latency hazards not covered by normal cache-miss events: ordering-related pipeline clears and expensive page-boundary accesses.
- Risks: only page-split misalignment is represented here; line splits are elsewhere (`MEM_UOPS_RETIRED.SPLIT*` in `cache.json`). Users can conflate page-split penalties with general unaligned-access behavior.
- Study notes: use this file when cache/TLB data looks normal but memory instructions still incur abnormal penalties or clears.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/other.json`
- Purpose: miscellaneous Goldmont PMU aliases for fetch-stall aggregates and hardware interrupt state/receipt.
- Important symbols/configuration: `FETCH_STALL.ALL` and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES` both use `EventCode 0x86`; `HW_INTERRUPTS.{RECEIVED,MASKED,PENDING_AND_MASKED}` share `0xCB` with different `UMask`s.
- Dependencies: standard core PMU JSON schema only.
- Integration role: catches residual front-end stall time not explained by the more specific frontend file and exposes interrupt masking/arrival behavior that can affect latency investigations.
- Risks: `FETCH_STALL.ALL` is broad and overlaps specific causes from both `frontend.json` and `cache.json`; it is a symptom counter, not a root-cause counter. Interrupt masking counters are cycle-based state counters, whereas `RECEIVED` is an event count.
- Study notes: treat this as the “glue” file. It is most useful when correlated with more specific frontend/cache/TLB events rather than used alone.
