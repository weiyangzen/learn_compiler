## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/metricgroups.json`
Purpose: static group-name catalog for CascadelakeX perf metrics. It maps human-facing metric group identifiers to short descriptions, mostly for Top-down Microarchitecture Analysis (TMA) taxonomy and spreadsheet-derived group labels.

Important symbols/configuration: keys are the only real payload. There are broad groups like `Backend`, `Frontend`, `Mem`, `Pipeline`, `Summary`; topdown hierarchy groups like `TopdownL1`..`TopdownL6` and duplicate lowercase-style aliases `tma_L1_group`..`tma_L6_group`; many category-specific `tma_*_group` entries such as `tma_backend_bound_group`, `tma_memory_bound_group`, `tma_ports_utilization_group`; and issue buckets like `tma_issue2P`, `tma_issueTLB`, `tma_issueSyncxn`. Several near-duplicates are intentional compatibility points, e.g. `MachineClears` and `Machine_Clears`, `MemoryBW` and `Memory_BW`, `MemoryLat` and `Memory_Lat`.

Dependencies/integration role: this file is data-only and depends on perf-side parsers understanding JSON object mappings from group name to description. It complements metric definition files by giving named group metadata for UI/report grouping, especially TMA drilldown levels and category rollups.

Risks: semantics live entirely in string keys, so typos or inconsistent naming will silently break lookups. Duplicated synonymous groups suggest backward-compatibility burden and possible fragmentation if producers/consumers choose different spellings. Descriptions are generic and do not encode validation rules, so correctness depends on external metric files matching these exact names.

Study notes: treat this as a controlled vocabulary, not executable logic. The most important thing to learn is the naming convention split between legacy broad groups, explicit `TopdownL*`, and `tma_*` category groups, since downstream metrics likely attach to one or more of these keys.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/other.json`
Purpose: PMU event manifest for miscellaneous CascadelakeX events not grouped into the pipeline file, with strong emphasis on offcore-response (`OCR.*`) filters plus a few power and interrupt counters.

Important symbols/configuration: each array entry is an event record with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and sometimes `MSRIndex`/`MSRValue`. The non-OCR entries include `CORE_POWER.LVL0_TURBO_LICENSE`, `...LVL1...`, `...LVL2...`, `CORE_POWER.THROTTLE`, and `HW_INTERRUPTS.RECEIVED`. Most of the file is a large `OCR.*` matrix sharing `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"`, with `MSRValue` selecting request type and response/snoop supplier. Families include `ALL_DATA_RD`, `ALL_PF_DATA_RD`, `ALL_PF_RFO`, `ALL_READS`, `ALL_RFO`, `OTHER`, `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, `PF_L3_RFO`. Response refinements include `ANY_RESPONSE`, `PMM_HIT_LOCAL_PMM.*`, and `SUPPLIER_NONE.*` variants like `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `NO_SNOOP_NEEDED`, `SNOOP_MISS`, `SNOOP_NONE`.

Dependencies/integration role: this is ABI-relevant perf event encoding data. Consumers must program generic PMU fields plus offcore-response MSRs exactly as declared. The paired `EventCode` and `MSRIndex` values imply integration with perf’s offcore-response event machinery for x86 server parts. PMM-specific names indicate support for persistent-memory visibility in higher-level analysis.

Risks: offcore events are fragile because correctness depends on the exact `MSRValue` bitmask; any bad constant produces valid-looking but wrong counts. The schema uses comma-separated strings for multi-register fields (`EventCode`, `MSRIndex`) rather than structured arrays, so parser behavior matters. There is visible description duplication/noise in many `BriefDescription` strings, which is harmless for counting but weakens documentation quality. All entries use `Counter: "0,1,2,3"`, so no visible guardrails prevent invalid use on unsupported counters or CPUs outside this specific arch directory.

Study notes: learn the pattern instead of memorizing each row. The request class is encoded in the `EventName` stem, while the response/snoop outcome is encoded in the suffix and materialized by `MSRValue`. The PMM-local variants are especially notable because they distinguish media-local hits from generic supplier/snoop outcomes.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/pipeline.json`
Purpose: main pipeline/performance event manifest for CascadelakeX core analysis. It defines architectural and model-specific PMU events for branch behavior, clocks, cache-miss activity, execution utilization, stalls, clears, uops, LSD, assists, and retirement.

Important symbols/configuration: records use the standard perf PMU JSON fields plus modifiers like `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `Errata`. Key event families:
- Branching: `BR_INST_RETIRED.*`, `BR_MISP_EXEC.*`, `BR_MISP_RETIRED.*`, with several PEBS-capable variants and `Errata: "SKL091"` on retired branch events.
- Clocks: `CPU_CLK_THREAD_UNHALTED.*`, `CPU_CLK_UNHALTED.*`, including fixed counters (`REF_TSC`, `THREAD`) and SMT-aware `*_ANY` forms.
- Cycle activity/stalls: `CYCLE_ACTIVITY.*`, `EXE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `RS_EVENTS.*`, `INT_MISC.*`, `MACHINE_CLEARS.*`.
- Frontend/decode/loop: `ILD_STALL.LCP`, `INST_DECODED.DECODERS`, `LSD.*`.
- Memory blocking and forwarding: `LD_BLOCKS.*`, `LD_BLOCKS_PARTIAL.ADDRESS_ALIAS`, `LOAD_HIT_PRE.SW_PF`.
- Port/uop accounting: `UOPS_DISPATCHED_PORT.PORT_0`..`PORT_7`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, `UOPS_RETIRED.*`.
- Retirement/instruction count: fixed `INST_RETIRED.ANY`, programmable `INST_RETIRED.ANY_P`, `NOP`, `PREC_DIST`, `TOTAL_CYCLES_PS`.
Aliases are present, e.g. `BR_INST_RETIRED.COND` vs `...CONDITIONAL`, `LSD.CYCLES_4_UOPS` vs `LSD.CYCLES_OK`, `CPU_CLK_THREAD_UNHALTED.*` mirroring `CPU_CLK_UNHALTED.*`.

Dependencies/integration role: this file is core perf-event configuration for profiling, sampling, and derived metrics. Fixed-counter entries inform perf that some events bypass programmable counters. `PEBS` marks precise-sampling-capable events. `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` alter hardware programming and are essential for higher-level TMA metrics and perf stat formulas. The errata annotations are important metadata for tooling or human interpretation.

Risks: alias duplication can cause confusion when selecting events or comparing reports. Errata-bearing events may be inaccurate under some conditions even when programmed correctly. Fixed-counter and programmable-counter variants with similar names (`INST_RETIRED.ANY` vs `ANY_P`, clock variants) can be mixed incorrectly in derived formulas. `CounterMask`/`Invert` events encode threshold or complement logic, so they are easy to misuse if treated as plain counters. Some descriptions note sampling caveats, e.g. `LOAD_HIT_PRE.SW_PF` can be polluted by locks, and `CPU_CLK_UNHALTED.REF_TSC` has sticky overflow behavior.

Study notes: organize this file by analysis domain, not by row order. The most reusable concepts are: fixed vs programmable counters; precise vs non-precise (`PEBS`) forms; SMT-aware `AnyThread` semantics; threshold/complement events using `CounterMask` plus `Invert`; and errata-tagged events that should be handled cautiously in research or tooling.
