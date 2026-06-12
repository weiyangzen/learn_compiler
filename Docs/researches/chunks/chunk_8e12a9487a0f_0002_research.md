# Chunk Research: chunk_8e12a9487a0f_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`
Line range: 6435-7766

## Scope

This chunk covers the final section of the Cascade Lake Xeon `memory.json` perf PMU event table. It begins in the middle of one JSON object for a deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HIT_OTHER_CORE_FWD` event, continues through a large block of deprecated `OFFCORE_RESPONSE.*` aliases that point users to newer `OCR.*` event names, then closes the file with RTM/TSX transaction events.

The visible entries are data records, not executable source. Each object describes one perf event selectable by `EventName`, `EventCode`, `UMask`, and related metadata. The first visible object is incomplete within this chunk because its `BriefDescription` starts at line 6434, just before the requested range. The chunk ends at the closing bracket of the top-level JSON array.

## APIs And Event Records

The chunk contributes event definitions consumed by Linux perf's PMU event tooling. The effective API surface is the JSON schema used by perf, with fields such as:

- `EventName`: user-visible perf event alias.
- `EventCode` and `UMask`: architectural event select and unit-mask encoding.
- `Counter`: allowed generic counters, consistently `0,1,2,3` in this chunk.
- `MSRIndex` and `MSRValue`: offcore response filter MSR programming for `OFFCORE_RESPONSE.*` events.
- `SampleAfterValue`: default sampling period, usually `100003` for offcore aliases and `2000003` for RTM/TSX events.
- `BriefDescription` and sometimes `PublicDescription`: human-readable metadata surfaced by perf list/help output.
- `Deprecated`: marks the offcore aliases as deprecated and tells users to prefer the corresponding `OCR.*` event.
- `PEBS`: present on `RTM_RETIRED.ABORTED`, with value `2`.

The visible event groups are:

- Deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.*` tail entries for remote hop-1 DRAM snoop outcomes.
- Deprecated `OFFCORE_RESPONSE.PF_L2_DATA_RD.*`, `OFFCORE_RESPONSE.PF_L2_RFO.*`, `OFFCORE_RESPONSE.PF_L3_DATA_RD.*`, and `OFFCORE_RESPONSE.PF_L3_RFO.*` groups, split by `L3_MISS`, `L3_MISS_LOCAL_DRAM`, `L3_MISS_REMOTE_DRAM`, and `L3_MISS_REMOTE_HOP1_DRAM` response scopes.
- `RTM_RETIRED.*` events for transaction start, commit, and abort categories.
- `TX_EXEC.MISC*` events for instructions or nesting patterns that may cause transactional aborts.
- `TX_MEM.*` events for transactional memory abort causes and HLE elision-buffer conditions.

## Control Flow And Data Pattern

There is no local runtime control flow. Perf's build-time and runtime event infrastructure will parse the top-level JSON array and map each object into generated or loaded PMU event aliases.

The data flow for the deprecated offcore aliases is repetitive and bitmask-oriented. Each alias uses `EventCode` `0xB7, 0xBB`, `UMask` `0x1`, counters `0,1,2,3`, an offcore `MSRIndex` pair of `0x1a6,0x1a7`, and a unique `MSRValue` selecting request type plus response class. The request side varies across L1D/software prefetch, L2 data read prefetch, L2 RFO prefetch, L3 data read prefetch, and L3 RFO prefetch. The response side varies across snoop outcomes such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS`, `SNOOP_MISS_OR_NO_FWD`, and `SNOOP_NONE`.

The transaction events use simpler architectural encodings:

- `RTM_RETIRED.*` uses `EventCode` `0xC9` with `UMask` values from `0x1` through category masks such as `0x80`.
- `TX_EXEC.MISC*` uses `EventCode` `0x5d` with bitmask `UMask` values `0x1`, `0x2`, `0x4`, `0x8`, and `0x10`.
- `TX_MEM.*` uses `EventCode` `0x54` with bitmask `UMask` values for conflict, capacity, HLE buffer mismatch/not-empty/unsupported-alignment/store-to-lock, and buffer-full conditions.

## State And Invariants

The main state encoded by this chunk is the mapping between perf alias names and hardware programming values. Important invariants visible here include:

- All visible `OFFCORE_RESPONSE.*` entries are marked deprecated and reference a replacement `OCR.*` name in `BriefDescription`.
- All visible `OFFCORE_RESPONSE.*` entries depend on offcore response MSRs `0x1a6` and `0x1a7`; the same event can be programmed through either event code `0xB7` or `0xBB`.
- Offcore aliases use a default `SampleAfterValue` of `100003`; transaction events use `2000003`.
- Counter eligibility is consistently limited to counters `0,1,2,3`.
- The chunk closes the JSON array, so the previous chunks must leave a syntactically valid sequence of comma-separated objects and this chunk must not add a trailing comma after the final object.
- The line range starts after the opening of the first object, so line-local analysis must treat the first visible entry as a continuation from line 6434.

## Dependencies

These records depend on the perf PMU event JSON schema and the Linux tools that parse this file under `tools/perf/pmu-events`. Downstream consumers include perf event alias generation, `perf list`, and runtime event lookup for Cascade Lake Xeon x86 PMUs.

The deprecated offcore records depend on hardware support for offcore response MSR filtering. Their correctness is tied to Intel Cascade Lake Xeon event encodings, including the meanings of event codes `0xB7`/`0xBB`, unit mask `0x1`, MSR indices `0x1a6`/`0x1a7`, and each `MSRValue` bit composition. The replacement `OCR.*` aliases referenced in descriptions are not defined in this visible chunk, so consumers need other portions of the event data to resolve the preferred names.

The RTM and TSX events depend on Intel TSX/HLE/RTM architectural behavior and on kernel/perf support for exposing these events. Some systems may have TSX disabled or constrained by microcode, kernel policy, or CPU errata; the JSON records themselves do not express those availability constraints.

## Risks

The largest maintenance risk is alias drift between deprecated `OFFCORE_RESPONSE.*` names and their referenced `OCR.*` replacements. If an `MSRValue` differs from the replacement event, or if the replacement name is renamed elsewhere, perf users may receive misleading migration guidance while the old alias still programs hardware.

Offcore response filters are dense bitmasks. A one-digit error in `MSRValue` can silently select a different request type, locality bucket, or snoop response. Because the entries are highly repetitive, copy/paste mistakes are plausible and hard to detect by visual inspection.

The first object is split across the chunk boundary. A per-chunk report or mechanical processor that assumes line 6435 starts a complete object would miss the `BriefDescription` from line 6434 and could misclassify the entry.

The final closing bracket is part of this chunk. Any future edit that appends events after `TX_MEM.HLE_ELISION_BUFFER_FULL` must restore comma placement and keep the top-level JSON valid.

RTM/HLE event descriptions are terse and rely on TSX terminology. They may be technically correct but are vulnerable to interpretation issues when TSX is disabled or when users expect abort categories to be mutually exclusive; `RTM_RETIRED.ABORTED` explicitly notes that multiple categories may count as one.

## Unresolved Cross-Chunk References

- The opening fields of the first visible event, including its `BriefDescription`, begin at line 6434 in the preceding chunk.
- The replacement `OCR.*` events referenced by every deprecated `OFFCORE_RESPONSE.*` description are not visible here and must be checked elsewhere in this file or related Cascade Lake event files.
- Earlier chunks define the beginning of the top-level JSON array and preceding memory/offcore event families, which are needed to understand full ordering and duplicate-name constraints.
- The perf parser, generated PMU event tables, and schema validation logic live outside this JSON data file.
- Hardware documentation for Cascade Lake offcore response filters and TSX event semantics is external to this repository chunk and is required to independently validate `MSRValue` bit meanings.
