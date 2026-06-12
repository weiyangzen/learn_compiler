# Chunk Research: chunk_7c9d9d8ff173_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`
Line range: 5929-12829

## Scope

This chunk is a middle slice of the Cascade Lake Xeon `uncore-cache.json` PMU event table. It is data-only JSON content consumed by perf's PMU event generator; it contains no executable functions, classes, macros, or direct runtime control flow.

The requested boundaries are not aligned to JSON object boundaries. Line 5929 is only the closing brace for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`, whose fields start before this chunk at line 5919. Lines 12826-12829 start `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, which continues after the requested end through line 12836. Counting overlapping records, the slice touches 633 event objects; 631 are fully contained in the line range.

The main semantic content is:

- Modern `UNC_CHA_*` CHA uncore-cache events for vertical ring egress, UPI credits, vertical ring utilization, writeback push, write-credit stalls, and external snoop responses.
- Deprecated legacy aliases using `UNC_C_*` and `UNC_H_*` names. These mostly redirect users to newer `UNC_CHA_*` event names through `BriefDescription` text.
- A uniform PMU unit of `CHA`, so `jevents.py` maps the generated PMU name to `uncore_cha`.

## APIs And Data Defined

Each event object is part of perf's JSON event API. The fields visible here are `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.

For fully contained records:

- There are 631 complete objects: 99 current events and 532 deprecated aliases.
- All complete events use `Counter: "0,1,2,3"`, `PerPkg: "1"`, `Unit: "CHA"`, and, except for one deprecated clockticks alias without an `EventCode`, an `EventCode` plus `UMask` pair.
- Current event families in this range include:
  - `UNC_CHA_TxR_VERT_CYCLES_FULL`, `UNC_CHA_TxR_VERT_CYCLES_NE`, `UNC_CHA_TxR_VERT_INSERTS`, `UNC_CHA_TxR_VERT_NACK`, `UNC_CHA_TxR_VERT_OCCUPANCY`, and `UNC_CHA_TxR_VERT_STARVED`.
  - `UNC_CHA_UPI_CREDITS_ACQUIRED` and `UNC_CHA_UPI_CREDIT_OCCUPANCY`.
  - `UNC_CHA_VERT_RING_AD_IN_USE`, `UNC_CHA_VERT_RING_AK_IN_USE`, `UNC_CHA_VERT_RING_BL_IN_USE`, and `UNC_CHA_VERT_RING_IV_IN_USE`.
  - `UNC_CHA_WB_PUSH_MTOI`, `UNC_CHA_WRITE_NO_CREDITS`, and `UNC_CHA_XSNP_RESP`.
- The current event encodings cover fixed event codes such as `0x90` through `0x93`, `0x98`, `0x9A`, `0x38`, `0x3B`, `0xA6`, `0xA8`, `0xAA`, `0xAC`, `0x56`, `0x5A`, and `0x32`, with subevents selected by `UMask`.
- Deprecated alias families include legacy `UNC_C_*` and `UNC_H_*` names for LLC lookup/victims, TOR inserts/occupancy, CHA agent credits, bypasses, ring use and starvation, RxC/RxR queue activity, snoops and snoop responses, TxR horizontal/vertical traffic, write/read no-credit events, and related cache-home-agent counters.

The generated API surface after `jevents.py` is a set of `struct pmu_event` rows. `EventName` becomes the lower-case event alias, `EventCode` and `UMask` become the event selector string, `BriefDescription` becomes `.desc`, `PublicDescription` becomes `.long_desc` when present, `Unit: "CHA"` becomes `.pmu = "uncore_cha"`, and `PerPkg`/`Deprecated` populate boolean flags.

## Control Flow

This JSON chunk has no internal branches or call flow. Its control-flow impact is through build-time generation and runtime lookup:

1. `tools/perf/pmu-events/jevents.py` traverses the model directory, parses this `.json` file, and constructs `JsonEvent` objects.
2. `JsonEvent` canonicalizes names and numeric values, maps `Unit: "CHA"` to the Linux PMU name `uncore_cha`, and records deprecation and per-package flags.
3. The generated `pmu-events.c` compiles these rows into perf's event tables.
4. At runtime, perf finds the table for the running CPU model and exposes aliases through functions such as `pmu_events_table__for_each_event()` and `pmu_events_table__find_event()`.
5. User commands such as `perf stat -e unc_cha_txr_vert_inserts.ad_ag0` resolve the alias to an uncore CHA event selector and umask.

Deprecated rows remain part of the lookup path unless filtered by presentation code. Their `BriefDescription` text is the only chunk-local link to the replacement `UNC_CHA_*` name; there is no structured `ReplacedBy` field.

## State And Data Effects

The chunk does not mutate state itself. The state it defines for generated perf tables includes:

- PMU selector state: event code and umask values used to program CHA uncore counters.
- Counter eligibility: all visible rows target CHA counters `0,1,2,3`.
- Aggregation scope: `PerPkg: "1"` means these events are package-scoped.
- Display and compatibility state: `Deprecated: "1"` marks legacy aliases, while `Experimental: "1"` marks most visible events as experimental.
- Documentation state: current events usually include `PublicDescription`; deprecated aliases usually omit it and instead use `BriefDescription` to point at the replacement name.

Hardware state affected by consumers is limited to performance monitoring configuration and reads. The events describe observation points in the CHA/cache-home-agent mesh, including Common Mesh Stop egress occupancy/full/not-empty/starvation, UPI credit occupancy/acquisition, vertical ring AD/AK/BL/IV use, writeback push destinations, memory-controller/SMI write-credit shortages, and external snoop response classifications.

## Dependencies

- `tools/perf/pmu-events/README` defines the PMU JSON contract and states that `jevents` generates `pmu-events.c` before the perf binary is built.
- `tools/perf/pmu-events/jevents.py` is the immediate parser/generator dependency. Its `JsonEvent` class consumes the fields in this chunk and maps `CHA` to `uncore_cha`.
- `tools/perf/pmu-events/pmu-events.h` defines `struct pmu_event`, including `name`, `event`, `desc`, `long_desc`, `pmu`, `perpkg`, and `deprecated`, which correspond to fields produced from this JSON.
- `tools/perf/pmu-events/arch/x86/cascadelakex/mapfile.csv` maps Cascade Lake Xeon CPU IDs to this event directory, making this file part of the generated table for those models.
- Perf runtime lookup/listing code depends on the generated table, including `pmu_events_table__for_each_event()` and `pmu_events_table__find_event()`.
- The actual availability of these aliases depends on Linux uncore PMU support for `uncore_cha` and on the target hardware exposing Cascade Lake Xeon CHA counters.

## Risks And Invariants

- Object-boundary risk: the requested line slice is not standalone JSON. Any chunk-local parser must include neighboring lines or treat the first and last records as partial.
- Alias replacement risk: deprecated records encode replacement information only in free text. Tooling that wants to follow aliases must parse strings such as `This event is deprecated. Refer to new event UNC_CHA_...`, which is fragile.
- Encoding correctness is critical. A wrong `EventCode` or `UMask` silently programs the wrong uncore counter while preserving a valid alias name.
- Name stability is part of the user-facing perf API. Renaming either current `UNC_CHA_*` events or deprecated `UNC_H_*`/`UNC_C_*` aliases can break scripts that use symbolic event names.
- `Experimental: "1"` is pervasive in this chunk, so downstream tests or documentation should not assume these events have the same stability as non-experimental core events.
- The `BriefDescription` for `UNC_CHA_TxR_VERT_CYCLES_FULL.*` says the queue was "Not Full" even though the event name and brief title say "Is Full". This contradiction is visible in the data and should be validated against Intel's source tables before anyone edits semantics.
- Deprecated rows generally omit `PublicDescription`; consumers must tolerate missing long descriptions.
- The single deprecated `UNC_C_CLOCKTICKS` row has no visible `EventCode`, so generation relies on `jevents.py` defaulting missing event code to zero. That may be intentional but is an outlier relative to the surrounding table.
- Repeated event codes across families are expected because umasks select subevents. Duplicate event-code checks must include `EventName` and `UMask`.

## Unresolved Cross-Chunk References

- The chunk begins with only the closing line of `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`; its actual fields are in the previous chunk at lines 5919-5928.
- The chunk ends inside `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`; its `EventCode`, `EventName`, `Experimental`, `PerPkg`, `UMask`, `Unit`, and closing brace are after the requested range at lines 12830-12836.
- The current event family immediately before this chunk includes `UNC_CHA_TxR_VERT_BYPASS.*`, ending at line 5918, and is referenced by deprecated aliases inside this chunk.
- Additional deprecated `UNC_H_XSNP_RESP.*` aliases continue after line 12829, so the full deprecated replacement block for external snoop responses is outside this chunk.
- Replacement targets named in deprecated `BriefDescription` strings are partly inside this chunk and partly outside it; a merged per-file view is needed to verify every target exists exactly once.
