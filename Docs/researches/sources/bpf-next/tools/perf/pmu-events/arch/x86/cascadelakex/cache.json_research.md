# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json/chunk-4665479460f1-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json/chunk-4665479460f1-00002-of-00003_research.md` |
| 3 | 524288-525323 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json/chunk-4665479460f1-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4665479460f1-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`

**Purpose:** Partial JSON event table for Intel Cascade Lake X cache/offcore PMU events consumed by `perf` PMU event tooling. The visible chunk defines many cache, memory-retirement, L2/L3, snoop, offcore request, offcore response, and OCR events with raw event encodings and metadata.

**Important symbols/configuration:** Each object is an event descriptor keyed mainly by `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Optional hardware/config fields include `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, `Deprecated`, `BriefDescription`, and `PublicDescription`. Notable event families visible include `CORE_SNOOP_RESPONSE.*`, `IDI_MISC.*`, `L1D.*`, `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_*`, `OCR.*`, `OFFCORE_REQUESTS*`, and deprecated `OFFCORE_RESPONSE.*`.

**Dependencies/integration role:** This is declarative data, not executable code. It depends on the perf PMU event parser understanding this schema and translating event descriptors into selectable perf event aliases. `OCR.*` and deprecated `OFFCORE_RESPONSE.*` entries use paired event codes `0xB7, 0xBB` plus `MSRIndex` values `0x1a6,0x1a7`, so integration relies on perf correctly programming offcore response MSRs alongside the raw event/umask.

**Risks:** The chunk is a partial file and ends mid-object, so full JSON validity cannot be confirmed from the prompt. Many `BriefDescription` strings are duplicated or mechanically generated, especially OCR/offcore entries, which may reduce user-facing clarity. Deprecated aliases remain present and must be preserved carefully because users or scripts may still reference them. Raw encodings are architecture-specific; incorrect `MSRValue`, `UMask`, `CounterMask`, or `AnyThread` values would silently produce misleading measurements.

**Study notes:** The visible data separates direct cache request counters from latency/outstanding counters and precise retired-load/store counters. `PEBS` plus `Data_LA` marks events suitable for precise memory sampling/address attribution. `CounterMask` converts some events into cycle-counting forms, such as cycles with outstanding misses. OCR naming encodes request class, cache/supplier state, and snoop outcome, while deprecated `OFFCORE_RESPONSE.*` entries point users toward equivalent `OCR.*` names.

### Chunk 2: `chunk-4665479460f1-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`

This chunk is a partial view of an x86 Cascade Lake Xeon PMU event JSON table for cache/offcore-response events. It consists of repeated JSON event objects with perf-style metadata: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and, for offcore events, `MSRIndex`/`MSRValue`.

Important visible symbols/configuration:
- Most entries are deprecated `OFFCORE_RESPONSE.*` aliases, each marked `"Deprecated": "1"` and pointing users to replacement `OCR.*` event names in `BriefDescription`.
- Offcore response events use `"EventCode": "0xB7, 0xBB"`, `"UMask": "0x1"`, counters `"0,1,2,3"`, and MSRs `"0x1a6,0x1a7"`.
- `MSRValue` encodes request type plus response/snoop supplier filters. Visible request classes include `ALL_PF_DATA_RD`, `ALL_PF_RFO`, `ALL_READS`, `ALL_RFO`, `DEMAND_CODE_RD`, `DEMAND_DATA_RD`, `DEMAND_RFO`, `OTHER`, `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, and `PF_L3_RFO`.
- Response categories include `ANY_RESPONSE`, `L3_HIT`, `L3_HIT_E`, `L3_HIT_F`, `L3_HIT_M`, `L3_HIT_S`, `PMM_HIT_LOCAL_PMM`, and `SUPPLIER_NONE`, with snoop variants such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `NO_SNOOP_NEEDED`, `SNOOP_MISS`, and `SNOOP_NONE`.
- Non-deprecated visible events at the end include `SQ_MISC.SPLIT_LOCK` and `SW_PREFETCH_ACCESS.ANY`.

Dependencies and integration role:
- This is data/configuration, not executable code. Its consumers are the perf PMU event parsing/generation paths implied by the `tools/perf/pmu-events` location.
- The binary-tooling relevance is high: event encodings map human-readable perf event names to hardware counter programming values, including offcore response MSR programming.

Risks:
- The chunk starts and ends mid-JSON, so validity cannot be assessed from this excerpt alone.
- Large repeated deprecated alias blocks are easy to mis-edit; one wrong `MSRValue`, replacement `OCR.*` name, or `EventCode`/`MSRIndex` pair would silently misprogram performance counters.
- Deprecated names remain present for compatibility, but users should prefer the referenced `OCR.*` replacements when available.
- String-valued numeric fields require downstream parsers to handle hex strings, comma-separated event codes/MSR indices, and decimal sample periods consistently.

Study notes:
- Treat `OFFCORE_RESPONSE.*` entries as legacy names whose key payload is the `MSRValue` filter.
- Compare families by low bits in `MSRValue`: request type changes while the higher response/snoop filter bits stay patterned.
- `SampleAfterValue` differs by event: most offcore entries use `100003`, while `SW_PREFETCH_ACCESS.ANY` uses `2000003`.
- `SQ_MISC.SPLIT_LOCK` is a simpler core event: no MSR fields, `EventCode` `0xF4`, `UMask` `0x10`, and a public description for split locks sent to uncore.

### Chunk 3: `chunk-4665479460f1-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`

Partial tail of a PMU event JSON array for Cascade Lake X cache-related events. The visible entries define software prefetch instruction execution counters under the `SW_PREFETCH_ACCESS.*` event family.

Important visible event definitions:

- `SW_PREFETCH_ACCESS.NTA`: `PREFETCHNTA`, `EventCode` `0x32`, `UMask` `0x1`
- `SW_PREFETCH_ACCESS.PREFETCHW`: `PREFETCHW`, `UMask` `0x8`
- `SW_PREFETCH_ACCESS.T0`: `PREFETCHT0`, `UMask` `0x2`
- `SW_PREFETCH_ACCESS.T1_T2`: `PREFETCHT1` or `PREFETCHT2`, `UMask` `0x4`

All visible entries share `Counter: "0,1,2,3"` and `SampleAfterValue: "2000003"`, indicating availability on general programmable counters 0-3 with the same default sampling period. The chunk ends the JSON array, so syntax correctness depends on the preceding unseen entries and the truncated first visible object.

Dependencies/integration: this is data consumed by perf PMU event tooling for x86 `cascadelakex`; event names, codes, and masks must match the expected PMU event schema and CPU model mapping.

Risks/study notes: because these entries differ only by `UMask`, copy/paste errors are the main risk. Validate that each mnemonic in `BriefDescription` matches the `EventName` suffix and `UMask`. The combined `T1_T2` event intentionally groups two instruction forms under one mask according to the visible description.
