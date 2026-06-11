## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-io.json`
- Purpose: data-only PMU event table for HaswellX `R2PCIe` uncore I/O/ring-stop monitoring.
- Important symbols/config: every record uses `EventName`, `EventCode`, optional `UMask`, `Counter`, `PerPkg=1`, `Unit="R2PCIe"`. Event families include `UNC_R2_CLOCKTICKS`, IIO credit acquisition/usage, ring utilization for `AD/AK/BL/IV`, ingress (`RxR_*`), egress (`TxR_*`), SBo credit occupancy/stalls, and NACK/bounce counters.
- Dependencies/integration: depends on the perf PMU-events JSON schema and HaswellX uncore PMU naming; intended to expose package-scoped aliases for the R2PCIe block.
- Risks: several tail entries look copy-pasted or mislabeled, especially `UNC_R2_TxR_NACK_CW.*` where `BriefDescription`, `EventName`, and `PublicDescription` disagree on direction/ring (`UP_AD`, `UP_AK`, `UP_BL` vs “CCW/CW” text). Counter availability is uneven (`0` only, `0,1`, or `0-3`), so not all related metrics can be collected simultaneously. Some occupancy/latency interpretations require pairing multiple events rather than standalone use.
- Study notes: read this by `EventCode` families rather than alphabetically. `0x7/0x8/0x9/0xA` are ring-use variants differentiated mostly by `UMask`; `0x32/0x33` are “credits used/acquired”; ingress and egress queue analysis usually needs `CYCLES_NE`, `INSERTS`, and `OCCUPANCY` together.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-memory.json`
- Purpose: HaswellX integrated memory controller (`iMC`) PMU catalog covering DRAM command traffic, queueing, power states, throttling, and fine-grained rank/bank access patterns.
- Important symbols/config: schema fields are the same core PMU-event fields plus `ScaleUnit="64Bytes"` on derived bandwidth-like aliases such as `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE`. Major families are `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_MAJOR_MODES`, power/CKE/throttle events, `RPQ/WPQ` queue events, and very large `RD_CAS_*` / `WR_CAS_*` rank-bank maps.
- Dependencies/integration: relies on perf’s JSON event schema and HaswellX `iMC` uncore PMU support; these definitions are package-scoped (`PerPkg=1`) and channel-local via the `iMC` unit.
- Risks: the file is repetitive and therefore error-prone. Many `PublicDescription` strings for rank-specific events still say “Rank 0” even when `EventName` is `RANK1`, `RANK4`, etc., so textual docs are not always trustworthy. Some events omit `EventCode` or `UMask` where other nearby entries have them (`UNC_M_CLOCKTICKS`, `UNC_M_DCLOCKTICKS`, some bank0 entries), which may reflect schema conventions or incomplete data. Counter pressure is significant because most events are restricted to `0-3`.
- Study notes: break the file into layers: command issuance (`ACT/CAS/PRE`), controller mode/power behavior, queue health (`RPQ/WPQ`), then bank/rank localization. The `RD_CAS_*` and `WR_CAS_*` blocks are essentially enumerations over rank and bank selectors encoded through `EventCode` plus `UMask`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/uncore-power.json`
- Purpose: HaswellX `PCU` uncore power-management PMU table for package/core C-state behavior, uncore frequency constraints, throttling, and residency accounting.
- Important symbols/config: `Unit="PCU"` and `PerPkg=1` throughout. Key families are `UNC_P_CLOCKTICKS`, per-core `*_TRANSITION_CYCLES`, per-core `DEMOTIONS`, frequency band/residency and min/max limit events, package C-state residencies, occupancy events using `Filter: occ_sel=*`, and thermal/PROCHOT/VR-hot indicators.
- Dependencies/integration: package-scoped power telemetry definitions for perf’s PMU-events layer; relies on filter support for occupancy events and per-core event naming baked into the PCU PMU.
- Risks: some naming/documentation appears inconsistent. `UNC_P_UFS_TRANSITIONS_NO_CHANGE` and `UNC_P_UFS_TRANSITIONS_RING_GV` share the same event code and same description text, which suggests ambiguity or duplication. Per-core tables are manual enumerations, so omissions or numbering mistakes are easy to introduce. Occupancy events depend on extra filter syntax rather than just `UMask`.
- Study notes: the file is best understood in three clusters: time base (`CLOCKTICKS`), residency/transition accounting (`PKG_RESIDENCY_*`, `*_TRANSITION_CYCLES`, demotions), and frequency/power limits (`FREQ_*`, `PROCHOT`, `VR_HOT`). `occ_sel` is a notable schema feature here because it encodes state choice outside `UMask`.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/virtual-memory.json`
- Purpose: core PMU event table for HaswellX virtual-memory translation behavior: DTLB/ITLB misses, page walks, EPT walks, page-walker cache hit levels, and TLB flushes.
- Important symbols/config: primary families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. Most records carry `SampleAfterValue`, and some have `Errata: HSD25`.
- Dependencies/integration: fits the generic core PMU-event schema rather than an uncore unit-specific schema; intended for translation and virtualization analysis in perf.
- Risks: interpretation is subtle because several events are composites (`STLB_HIT`, `WALK_COMPLETED`) while others split by page size. `PAGE_WALKER_LOADS.*L3` and `*MEMORY` explicitly note erratum `HSD25`, so measurements may need caution. Some descriptions contain small copy/paste inaccuracies (`ITLB_MISSES` text mentioning DTLB/store wording).
- Study notes: pair cause/duration events when studying translation cost: e.g. `MISS_CAUSES_A_WALK` plus `WALK_DURATION`, then drill into page size and walker load location. EPT-prefixed events separate guest-translation overhead from normal page-table walks.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/cache.json`
- Purpose: Ice Lake core PMU event catalog for cache hierarchy behavior, memory instruction retirement, offcore requests, offcore response filtering, and software/hardware prefetch traffic.
- Important symbols/config: major families are `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_*`, `OCR.*`, `OFFCORE_REQUESTS*`, `SQ_MISC.*`, and `SW_PREFETCH_ACCESS.*`. Notable extra fields include `Data_LA`, `CounterMask`, `EdgeDetect`, `Deprecated`, and offcore-programming fields `MSRIndex`/`MSRValue`. `OCR.*` records use paired event codes `0xB7, 0xBB`.
- Dependencies/integration: depends on perf support for complex offcore-response events that require MSR programming in addition to ordinary event select/umask encoding. This file is clearly richer than a simple alias list because it embeds the filter MSR payload.
- Risks: this is a high-complexity table with many near-duplicate `OCR.*` entries; a wrong `MSRValue` would silently change semantics. Some events are marked deprecated (`L2_RQSTS.MISS`, `L2_RQSTS.REFERENCES`) and should not be preferred. Several definitions are occupancy-style counters where `CounterMask`/`EdgeDetect` changes meaning materially (`FB_FULL_PERIODS`, `PENDING_CYCLES`, `CYCLES_WITH_*`).
- Study notes: separate the file into four modes of use: cache-local (`L1D/L2`), retired-load/store source attribution (`MEM_*`), offcore issuance/outstanding (`OFFCORE_REQUESTS*`), and fully filtered response classification (`OCR.*`). The `OCR.*` block is the ABI-sensitive part because it couples JSON schema to MSR programming details.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/counter.json`
- Purpose: counter-topology metadata for Ice Lake PMU units rather than event definitions.
- Important symbols/config: three unit entries are present: `core` with `CountersNumFixed=4` and `CountersNumGeneric=8`, `ARB` with `2` generic counters, and `CLOCK` with `1` fixed counter.
- Dependencies/integration: likely consumed alongside per-unit event tables to describe scheduling capacity and legal counter placement.
- Risks: numeric values are inconsistently typed (`"4"` as strings in most places, bare `1` for `CLOCK.CountersNumFixed`), so parsers must tolerate mixed JSON number/string encodings. The file is tiny but schema-sensitive.
- Study notes: this file is the hardware-capacity companion to event JSONs; it matters when reasoning about multiplexing pressure and whether an event family can fit on fixed vs generic counters.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/floating-point.json`
- Purpose: Ice Lake floating-point PMU table focused on retired FP arithmetic width/type breakdowns and FP assist counting.
- Important symbols/config: key events are `ASSISTS.FP` and the `FP_ARITH_INST_RETIRED.*` family spanning scalar, 128/256/512-bit, packed single/double, and aggregate flop-class aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`. All use core counters `0-7`.
- Dependencies/integration: standard perf core PMU schema; semantically tied to SIMD width and precision distinctions rather than uncore units.
- Risks: these counters are easy to misuse because descriptions repeatedly note special counting rules for fused operations and `DPP`, and several events require MXCSR `DAZ`/`FTZ` settings for correct interpretation. Aggregate aliases overlap with more specific width/type aliases, so summing them naively would double count.
- Study notes: the file is organized around semantic rollups: exact lane-width/type counters, broader flop buckets (`4_FLOPS`, `8_FLOPS`), and whole-class totals (`SCALAR`, `VECTOR`). Start with `VECTOR`/`SCALAR`, then refine into precision and width only if needed.
