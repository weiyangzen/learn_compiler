# Chunk Research: chunk_2667c182854e_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 6677-13385

## Scope

This chunk is a middle slice of the Cascade Lake X cache PMU event JSON table used by Linux perf's PMU events pipeline. It contains mostly generated/static event metadata rather than executable code. The visible complete records are 608 deprecated `OFFCORE_RESPONSE.*` aliases, followed by `SQ_MISC.SPLIT_LOCK` and `SW_PREFETCH_ACCESS.ANY`. The range also includes two chunk-boundary fragments: line 6677 is the final `UMask` field and close of an `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.HITM_OTHER_CORE` object that began before the chunk, while lines 13384-13385 begin the next `SW_PREFETCH_ACCESS.NTA` object.

The dominant purpose of this slice is compatibility: old `OFFCORE_RESPONSE` event names are retained with `Deprecated: "1"` and `BriefDescription` strings pointing users to equivalent `OCR.*` names.

## APIs And Data Contract

The "API" here is the perf PMU event JSON schema consumed by tooling under `tools/perf/pmu-events`, not C-callable functions. Each complete offcore alias record uses a repeated shape:

- `BriefDescription`: deprecation notice naming the replacement `OCR.*` event.
- `Counter`: fixed to `0,1,2,3`.
- `Deprecated`: fixed to `"1"`.
- `EventCode`: fixed to `"0xB7, 0xBB"`, allowing either offcore response selector.
- `EventName`: legacy `OFFCORE_RESPONSE.<request>.<supplier-or-hit-state>.<snoop-state>` name.
- `MSRIndex`: fixed to `"0x1a6,0x1a7"` for offcore response MSR programming.
- `MSRValue`: request/result/snoop mask value for the selected legacy event.
- `SampleAfterValue`: fixed to `"100003"` for the offcore records.
- `UMask`: fixed to `"0x1"`.

The two non-deprecated complete records at the end use simpler architectural event encodings:

- `SQ_MISC.SPLIT_LOCK` uses event code `0xF4`, umask `0x10`, counters `0,1,2,3`, sample period `100003`, and a public description for cache-line split locks sent to uncore.
- `SW_PREFETCH_ACCESS.ANY` uses event code `0x32`, umask `0xf`, counters `0,1,2,3`, sample period `2000003`, and counts executed software prefetch instructions across PREFETCHNTA, PREFETCHW, PREFETCHT0, PREFETCHT1, and PREFETCHT2.

## Event Families

Visible complete `OFFCORE_RESPONSE` aliases are organized as repeated request families:

- `ALL_PF_DATA_RD`: 44 complete aliases in this chunk, because the family begins in the previous chunk.
- `ALL_PF_RFO`: 47 aliases.
- `ALL_READS`: 47 aliases.
- `ALL_RFO`: 47 aliases.
- `DEMAND_CODE_RD`: 47 aliases.
- `DEMAND_DATA_RD`: 47 aliases.
- `DEMAND_RFO`: 47 aliases.
- `OTHER`: 47 aliases.
- `PF_L1D_AND_SW`: 47 aliases.
- `PF_L2_DATA_RD`: 47 aliases.
- `PF_L2_RFO`: 47 aliases.
- `PF_L3_DATA_RD`: 47 aliases.
- `PF_L3_RFO`: 47 aliases.

Within each full request family, the aliases enumerate a consistent matrix of response categories:

- `ANY_RESPONSE`.
- `L3_HIT` combined with snoop outcomes such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `SNOOP_HIT_WITH_FWD`, `SNOOP_MISS`, and `SNOOP_NONE`.
- MESI-qualified L3 hits: `L3_HIT_E`, `L3_HIT_F`, `L3_HIT_M`, and `L3_HIT_S`, each with the visible snoop/result variants used in the file.
- Persistent-memory local hit variants under `PMM_HIT_LOCAL_PMM`.
- `SUPPLIER_NONE` variants.

## Control Flow

There is no local runtime control flow in this chunk. Perf's build-time/event-loading control flow is implied:

1. The JSON array is parsed as a sequence of PMU event descriptions.
2. Event records are converted into perf event tables or runtime PMU aliases.
3. For deprecated `OFFCORE_RESPONSE.*` entries, consumers can still resolve legacy names while user-facing metadata directs users to `OCR.*` replacements.
4. When a user selects one of these events, perf must program the selected event code/umask and, for offcore events, the corresponding `MSRIndex`/`MSRValue` pair.

The visible data relies on order and object completeness only at JSON-array level. Individual entries are independent; there are no local references between objects beyond the repeated naming and mask pattern.

## State And Dependencies

The chunk mutates no runtime state by itself. Its state is declarative PMU metadata:

- Deprecated alias state is encoded with `Deprecated: "1"`.
- Offcore response filter state is encoded as `MSRValue`, with `MSRIndex` selecting the offcore response MSRs `0x1a6` and `0x1a7`.
- Counter eligibility is limited to programmable counters `0,1,2,3`.
- Default sampling periods differ by family: `100003` for offcore and split-lock records, `2000003` for software prefetch access.

Dependencies visible from the data include:

- The perf PMU event JSON parser and generated table tooling must understand fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `Deprecated`, `MSRIndex`, `MSRValue`, `BriefDescription`, and `PublicDescription`.
- Hardware support is Cascade Lake X-specific and depends on Intel offcore response MSR semantics for `0x1a6`/`0x1a7`.
- Replacement event names in `BriefDescription` depend on corresponding `OCR.*` entries elsewhere in this same JSON file or neighboring chunks.
- Consumers must preserve comma-separated alternatives in `EventCode` and `MSRIndex`, not treat them as scalar integers.

## Risks And Invariants

- The range is not self-contained JSON. A chunk-level reader must merge with adjacent chunks before validating the full array.
- The `ALL_PF_DATA_RD` family is incomplete inside this range; at least the preceding `ANY_RESPONSE`, `L3_HIT.ANY_SNOOP`, and `L3_HIT.HITM_OTHER_CORE` context is outside or partly outside the chunk.
- The final `SW_PREFETCH_ACCESS.NTA` object is only started in this range. Its encoding and relation to `SW_PREFETCH_ACCESS.ANY` must be completed from the next lines.
- Deprecated aliases must continue to map to the exact legacy `MSRValue` masks. Any mechanical rename to `OCR.*` without preserving masks would risk breaking scripts that still request `OFFCORE_RESPONSE.*` names.
- `SNOOP_NOT_NEEDED` appears in PMM-local names while many other families use `NO_SNOOP_NEEDED`; consumers should treat these as literal event-name components, not normalize them casually.
- The repeated `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"` pair is an important invariant for offcore response aliases. Schema code that assumes one event code or one MSR index per row would mishandle this data.
- `SQ_MISC.SPLIT_LOCK` includes `PublicDescription` while most records here only have `BriefDescription`; report generation and documentation tooling should tolerate optional description fields.

## Unresolved Cross-Chunk References

- The object ending at line 6678 begins before this range and should be interpreted with the previous chunk.
- The `SW_PREFETCH_ACCESS.NTA` object beginning at lines 13384-13385 continues after this range.
- The replacement `OCR.*` targets named in every deprecated `BriefDescription` are not defined in this slice and must be resolved elsewhere in `cache.json`.
- The complete JSON array open, final close, and surrounding event families are outside this chunk.
- The perf parser/generator code that consumes these records is outside this source file, so exact validation, generated C output, and UI behavior require cross-file research under `tools/perf/pmu-events`.
