## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/pipeline.json`
- Purpose: large declarative PMU event catalog for Panther Lake core and atom pipeline behavior. It mixes architectural events, microarchitectural pipeline/stall signals, branch/retire counters, TMA/topdown slots, divider usage, execution-port utilization, and recovery/clear events.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `Deprecated`, `MSRIndex`/`MSRValue`, `SampleAfterValue`, and `Unit`. `Unit` splits semantics between `cpu_core` and `cpu_atom`; several names exist twice with different encodings/descriptions by unit.
- Notable symbol families: `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `EXE_ACTIVITY.*`, `INST_RETIRED.*`, `INT_MISC.*`, `LD_BLOCKS.*`, `TOPDOWN.*`, `TOPDOWN_*`, `UOPS_*`, and `ARITH.*`. Precise/TPEBS variants are explicitly encoded as separate events rather than flags on the base event.
- Dependencies/configuration visible in file: some events require fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.*`, `TOPDOWN.SLOTS`), some are restricted to specific programmable counters, and some require auxiliary MSR programming (`MSRIndex`/`MSRValue`) or LBR enablement (`MISC_RETIRED.LBR_INSERTS`).
- Integration role: path and schema indicate this is the main per-architecture event-definition source for perf PMU lookup on Panther Lake; tools can resolve human event names into raw encodings and metadata.
- Risks: high alias density and duplication across `cpu_core`/`cpu_atom`; deprecated names remain active aliases; identical `EventName` with different `EventCode`/`UMask` per unit can cause wrong-event selection if unit handling is loose; PEBS/TPEBS and MSR-backed events need special handling beyond raw `EventCode`.
- Study notes: read it as several subcatalogs rather than one flat file. First separate atom vs core, then architectural vs model-specific, then precise vs non-precise aliases. The `TOPDOWN.*`/`UOPS_RETIRED.SLOTS`/`TOPDOWN.SLOTS(_P)` cluster is the backbone for top-down analysis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/uncore-memory.json`
- Purpose: tiny uncore iMC catalog for DRAM traffic accounting on Panther Lake.
- Important fields: `EventName`, `EventCode`, `Counter`, `PerPkg`, `Unit`. All entries use `Unit: "iMC"` and `PerPkg: "1"`, marking package-scoped integrated-memory-controller counters rather than per-core PMU events.
- Notable events: `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, and `UNC_M_TOTAL_DATA`; the last counts 32-byte chunks per DDR channel and is the only bandwidth-like aggregate in the file.
- Dependencies/configuration: only counters `0..4` are exposed here; no `UMask` or MSR override is shown, so the schema is simpler than core PMU tables.
- Integration role: provides the uncore-memory subset of Panther Lake PMU metadata, complementing core/atom pipeline files with package-level DRAM activity.
- Risks: the file is intentionally minimal, so analysis built only from it will miss LLC/offcore context; `UNC_M_TOTAL_DATA` counts chunks, not bytes directly, so consumers must scale correctly.
- Study notes: good starting point for package bandwidth metrics; pair reads/writes with `TOTAL_DATA` when checking whether tooling distinguishes commands from transferred data.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/virtual-memory.json`
- Purpose: Panther Lake TLB/page-walk event catalog covering load, store, and instruction-side translation behavior plus one load-blocked-on-DTLB event.
- Important fields: same raw PMU schema as other event files, with strong `Unit` split between `cpu_atom` and `cpu_core`. Core entries often use different `EventCode` values (`0x11`/`0x12`/`0x13`) than atom entries (`0x08`/`0x49`/`0x85`) for similarly named events.
- Notable symbol groups: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `LD_BLOCKS.DTLB_MISS`. Each group includes `MISS_CAUSED_WALK`, `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, size-specific walk completions, and `WALK_PENDING`.
- Dependencies/configuration: `CounterMask: "1"` on `WALK_ACTIVE` indicates cycle-threshold style counting; `PublicDescription` often clarifies whether counts are cycles, outstanding walks per cycle, or completed walks.
- Integration role: translation-focused PMU metadata for Panther Lake, likely feeding perf’s virtual-memory/TLB event namespace under this architecture directory.
- Risks: same event names across core/atom map to different raw encodings; `WALK_ACTIVE` and `WALK_PENDING` are easy to misread because one is thresholded cycles and the other is occupancy-style accumulation; page-size-specific events exist only for some units.
- Study notes: distinguish edge/count semantics carefully. `STLB_HIT` means no walk started; `MISS_CAUSED_WALK` marks walk initiation; `WALK_COMPLETED*` marks finished translations; `WALK_PENDING` is occupancy, useful for latency pressure rather than miss counts.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/cache.json`
- Purpose: Rocket Lake cache/memory-hierarchy event catalog spanning L1/L2/L3 behavior, load/store retirement by data source, offcore requests, software prefetches, and offcore-response filter (`OCR.*`) encodings.
- Important fields: standard PMU keys plus `Data_LA` for load/store attribution and many `MSRIndex`/`MSRValue` pairs for `OCR.*` events. `EventCode` can be a pair (`"0xB7, 0xBB"`) for offcore-response setup.
- Notable symbol groups: `L1D_*`, `L2_LINES_*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.MISS`, `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `OFFCORE_REQUESTS*`, `OCR.*`, `SQ_MISC.*`, `SW_PREFETCH_ACCESS.*`.
- Dependencies/configuration: `OCR.*` entries clearly depend on extra MSR programming and encode request class plus response filters in `MSRValue`; `OFFCORE_REQUESTS_OUTSTANDING.*` uses `CounterMask` to distinguish occupancy from “cycles with at least one” forms.
- Integration role: Rocket Lake’s main cache/offcore taxonomy, tying together on-core cache misses, retired memory-source attribution, and filtered uncore-facing request classes.
- Risks: this is the densest file in the set. `OCR.*` names differ only in suffix while `MSRValue` changes substantially, so transcription or generator bugs would be hard to spot; `DRAM` and `LOCAL_DRAM` pairs use the same visible `MSRValue` here; `Data_LA` events imply special sampling/address capabilities that generic consumers may ignore.
- Study notes: treat the file in layers: on-core cache events (`L1D_*`, `L2_*`), retired-source attribution (`MEM_*RETIRED*`), then offcore request generation (`OFFCORE_REQUESTS*`) and finally response-filtered offcore classification (`OCR.*`). The `OCR` block is effectively a filter-programming table, not just raw event metadata.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/counter.json`
- Purpose: hardware counter-capacity manifest for Rocket Lake units.
- Important fields: `Unit`, `CountersNumFixed`, `CountersNumGeneric`. Units listed are `core`, `ARB`, and `CLOCK`.
- Configuration visible: `core` exposes 4 fixed and 8 generic counters; `ARB` exposes 2 generic counters and no fixed counters; `CLOCK` exposes 1 fixed counter only.
- Integration role: provides structural PMU-capability metadata rather than events, likely used to validate counter availability per unit.
- Risks: numeric values are inconsistently encoded as strings and integers; consumers need tolerant parsing. The unit names are terse and require matching logic elsewhere.
- Study notes: use this as a constraint file when reading Rocket Lake event tables: not every event’s advertised counter set can exceed these unit capacities.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/floating-point.json`
- Purpose: Rocket Lake floating-point/FP-arithmetic event catalog, mostly centered on retired arithmetic instruction classes and FP assists.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; descriptions encode semantic weighting such as FLOPs-per-instruction and cases where some instructions count twice.
- Notable symbol groups: `ASSISTS.FP` and `FP_ARITH_INST_RETIRED.*`, including scalar, vector-width-specific, and aggregate aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`.
- Dependencies/configuration: descriptions repeatedly state that MXCSR `DAZ` and `FTZ` flags need to be set for the `FP_ARITH_INST_RETIRED.*` events, which is unusual because the requirement is documented in prose rather than a dedicated field.
- Integration role: specialized FP-performance catalog for perf on Rocket Lake, enabling flop-width and scalar/vector breakdowns from retired instruction classes.
- Risks: these are not simple instruction counts; many entries scale counts by elements or double-count fused operations, so metric consumers must not interpret raw counts as “instructions retired” without adjustment. Aggregate aliases overlap with width-specific events.
- Study notes: separate “instruction class counters” from “derived flop meaning.” `SCALAR`, `*_PACKED_*`, and `VECTOR` are overlapping views, not disjoint bins.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/frontend.json`
- Purpose: Rocket Lake front-end PMU catalog covering branch-address clears, decode/uop-delivery paths, I-cache stalls, DSB/MITE/MS transitions, and precise retired-frontend-latency events.
- Important fields: standard PMU metadata plus heavy use of `MSRIndex`/`MSRValue` for `FRONTEND_RETIRED.*` precise events. `CounterMask`, `EdgeDetect`, and `Invert` are used for cycle-threshold and “FE was OK” style encodings.
- Notable symbol groups: `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies/configuration: `FRONTEND_RETIRED.LATENCY_GE_*` entries are parameterized by MSR values that encode latency thresholds; `FRONTEND_RETIRED.*MISS` entries also depend on MSR setup, so their precision is not visible from `EventCode` alone.
- Integration role: this file supplies the front-end diagnosis vocabulary for Rocket Lake, especially for fetch latency vs bandwidth issues and DSB/MITE/MS path behavior.
- Risks: several events are explicit aliases (`DECODE.LCP`, `ICACHE_DATA.STALLS`, `ICACHE_TAG.STALLS`), so duplicate reporting is possible if tooling treats aliases as independent metrics; `FRONTEND_RETIRED` thresholds are easy to misuse because names differ only by suffix while MSR values carry the real selector logic.
- Study notes: read in two halves: delivery-path telemetry (`IDQ.*`, `DSB2MITE_*`, `BACLEARS`, `ICACHE_*`) and sampled retired blame events (`FRONTEND_RETIRED.*`). The latter are better for attribution; the former are better for aggregate throughput diagnosis.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/memory.json`
- Purpose: Rocket Lake memory/transactional-memory catalog combining stall events, TSX/HLE/RTM execution outcomes, load-latency sampling thresholds, and DRAM/L3-miss offcore-response classifications.
- Important fields: standard PMU keys plus `Data_LA`, `MSRIndex`/`MSRValue` for load-latency and `OCR.*` filters. The load-latency family uses one `EventCode` with different MSR thresholds.
- Notable symbol groups: `CYCLE_ACTIVITY.*`, `HLE_RETIRED.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.*.{DRAM,L3_MISS,LOCAL_DRAM}`, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`.
- Dependencies/configuration: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` requires `Data_LA` and MSR threshold programming; `OCR.*` again depends on offcore-response MSRs; transaction-abort classes are split into architectural retire events and lower-level transactional memory causes.
- Integration role: fills Rocket Lake’s memory-latency and TSX-specific gaps left by `cache.json`, especially for sampled long-latency loads and transactional abort diagnosis.
- Risks: repeated `DRAM`/`LOCAL_DRAM` pairs with identical visible filter values may represent intentional aliases but can confuse higher-level metric grouping; load-latency thresholds are overlapping, not disjoint histograms; TSX/HLE events are only meaningful on systems/features that actually expose those modes.
- Study notes: separate three themes: latency/stall (`CYCLE_ACTIVITY`, `MEM_TRANS_RETIRED`, `OFFCORE_REQUESTS_OUTSTANDING` companion in other file), source classification (`OCR.*`), and transactional execution (`HLE_*`, `RTM_*`, `TX_*`). Overlap across `cache.json` and this file is intentional: one is hierarchy/request oriented, this one adds latency and TSX semantics.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/metricgroups.json`
- Purpose: name-to-description map for Rocket Lake metric groups, especially Top-down Microarchitecture Analysis groupings and issue-oriented buckets.
- Important symbols/configuration: keys are group identifiers (`TopdownL1`, `tma_backend_bound_group`, `MemoryLat`, `Flops`, `DSB`, `tma_issueTLB`, etc.); values are short labels describing grouping intent, not formulas or event lists.
- Structure: it mixes user-facing thematic groups (`CacheHits`, `Compute`, `MemoryBound`) with detailed internal/topdown group namespaces (`tma_L1_group` through `tma_L6_group`, `tma_*_group`, `tma_issue*`).
- Integration role: metadata layer for organizing metrics into families; unlike event JSON files, this does not define encodings, only taxonomy.
- Risks: many near-duplicate names differ only by casing or naming convention (`MachineClears` vs `Machine_Clears`, `TopdownL*` vs `tma_L*_group`, `MemoryBW` vs `Memory_BW`), which can create lookup ambiguity if normalization is aggressive.
- Study notes: this file is best read as a controlled vocabulary. It tells you what grouping labels exist, but not how metrics are computed or which events populate them.
