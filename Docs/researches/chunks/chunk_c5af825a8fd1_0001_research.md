# Chunk Research: chunk_c5af825a8fd1_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 1-6676

## Scope

This chunk is the first half of the Cascade Lake X x86 cache PMU event JSON file consumed by perf's `pmu-events` generation pipeline. It starts at the opening JSON array and includes complete event objects through `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.ANY_SNOOP`, then ends inside the next deprecated offcore-response event object.

The full file has 1,280 event objects and 13,416 lines. Within this line range, 665 complete event records are visible before the split object, covering core snoop responses, IDI writeback policy events, L1/L2/L3 cache events, retired memory events, most of the modern `OCR.*` offcore-response aliases in the first half of the file, and the beginning of deprecated `OFFCORE_RESPONSE.*` aliases.

## APIs And Data Defined

The API surface is declarative data rather than C functions. Each JSON object defines a named perf PMU event alias that `tools/perf/pmu-events/jevents.py` lowers into generated C tables for lookup by event name.

The visible complete records use these JSON keys:

- `EventName`: public event alias, later lowercased by `jevents.py` for matching.
- `EventCode` and `UMask`: raw architectural/config event selector fields. Most ordinary core events use a single event code; offcore-response records use `EventCode` `0xB7, 0xBB` with `UMask` `0x1`.
- `Counter`: allowed programmable counters, consistently `0,1,2,3` in this chunk.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and, for 63 complete records, `PublicDescription`: short and long descriptions shown in perf event listings/help.
- Optional control metadata: `CounterMask`, `AnyThread`, `Errata`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Deprecated`.

The complete events in this range group as follows:

- `CORE_SNOOP_RESPONSE.*`: seven snoop response encodings on event `0xEF`.
- `IDI_MISC.*`: writeback downgrade/upgrade hints on event `0xFE`.
- `L1D.*` and `L1D_PEND_MISS.*`: L1 data replacement and pending-miss/fill-buffer pressure events on event `0x51` and `0x48`.
- `L2_LINES_IN.*`, `L2_LINES_OUT.*`, `L2_RQSTS.*`, and `L2_TRANS.*`: L2 line movement, requests, hits, misses, RFO/code/prefetch traffic, and writebacks.
- `LONGEST_LAT_CACHE.*`: L3 reference/miss events with `Errata` `SKL057`.
- `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `MEM_LOAD_L3_MISS_RETIRED.*`, and `MEM_LOAD_MISC_RETIRED.*`: retired memory instruction/source events, many marked `PEBS` and `Data_LA`.
- `OCR.*`: 537 complete modern offcore-response aliases using `MSRIndex` `0x1a6,0x1a7` and per-event `MSRValue` filters.
- `OFFCORE_REQUESTS*`: request and outstanding-request counter events.
- `OFFCORE_RESPONSE.*`: 49 complete deprecated aliases in this chunk, pointing users to corresponding `OCR.*` names.

Notable counts among the complete records in this chunk: 586 records require `MSRIndex`/`MSRValue`, 50 complete records are marked `Deprecated`, 25 complete records are marked `PEBS`, 26 include `Data_LA`, two include `Errata`, seven include `CounterMask`, and one uses `AnyThread`.

## Control Flow

There is no runtime control flow in this JSON file. The control flow is in the build and lookup pipeline that consumes it:

1. The perf build runs `tools/perf/pmu-events/jevents.py` over model-specific JSON files under `tools/perf/pmu-events/arch`.
2. `jevents.py` reads each object, parses fields such as `EventCode`, `EventName`, descriptions, `PEBS`, `MSRIndex`, `MSRValue`, and deprecation metadata, and emits compressed generated C data in `pmu-events.c`.
3. Generated helpers such as `pmu_events_table__for_each_event` and `pmu_events_table__find_event` decompress records and find aliases by name for the matching CPU/PMU table.
4. Perf parse/list code can then expose these aliases to commands such as `perf list` and translate selected aliases into PMU config terms.

For offcore-response events, the data-driven path also carries `MSRIndex` and `MSRValue`: the event alias is not just the event select/umask pair but also a filter value for offcore response MSRs `0x1a6`/`0x1a7`. The split between `OCR.*` and deprecated `OFFCORE_RESPONSE.*` names is handled by separate alias records with different names and deprecation metadata, not by conditional logic in this file.

## State And Data Effects

This chunk has no mutable state and performs no direct hardware access. Its data affects generated perf state:

- Event names become discoverable alias strings in generated PMU event tables.
- `EventCode`, `UMask`, `Counter`, `CounterMask`, and `AnyThread` constrain the PMU config perf builds for selected events.
- `MSRIndex`/`MSRValue` fields define offcore-response filter programming requirements for the `OCR.*` and deprecated `OFFCORE_RESPONSE.*` aliases.
- `PEBS` and `Data_LA` mark events that support precise sampling and load address capture in perf metadata.
- `Deprecated` changes how aliases should be presented to users and points old `OFFCORE_RESPONSE.*` names toward `OCR.*` replacements.
- `Errata` contributes spec-update text to generated event descriptions.

Incorrect data here would not change perf control flow directly, but it can cause perf to program incorrect counters/MSRs, hide or mislabel valid aliases, advertise unsupported precise sampling, or direct users toward stale/deprecated event names.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the main generator that parses these JSON fields and emits generated event tables.
- `sources/linux/tools/perf/pmu-events/Build`, `Makefile.perf`, and `Makefile.config` wire JSON event generation into the perf build unless `NO_JEVENTS=1` is used.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps x86 CPU IDs/models to model directories such as `cascadelakex`; this chunk alone does not decide when the table is selected.
- Generated `pmu-events.c` and public `pmu-events.h` provide runtime table accessors such as `pmu_events_table__find_event` and `perf_pmu__find_events_table`.
- Perf parser/listing tests under `sources/linux/tools/perf/tests` exercise PMU event alias parsing and lookup behavior.
- The semantics of individual Intel event codes, PEBS eligibility, offcore-response MSR bit fields, and erratum `SKL057` depend on Intel CPU performance-monitoring documentation outside this chunk.

## Risks And Invariants

- The JSON structure must remain a valid array of objects. This line range ends mid-object, so chunk-local parsing of only lines 1-6676 is intentionally invalid JSON unless the next chunk is included.
- Event aliases are string APIs. Renaming `OCR.*`, `OFFCORE_RESPONSE.*`, `MEM_LOAD_RETIRED.*`, or other names can break user scripts and perf tests even when the numeric encoding is unchanged.
- `EventCode` values containing comma-separated alternatives, especially `0xB7, 0xBB`, must be preserved. `jevents.py` parses the first code for `eventcode`, while the alias still carries offcore MSR metadata; changing the string shape can alter generation.
- The `MSRIndex`/`MSRValue` pairs are critical for offcore-response aliases. Most visible aliases share `MSRIndex` `0x1a6,0x1a7` and `UMask` `0x1`, so the main differentiator is the per-event `MSRValue`.
- Deprecated aliases should remain paired with their replacement `OCR.*` aliases until intentionally removed; otherwise older user-facing event names lose migration guidance.
- `PEBS` and `Data_LA` flags are observable capabilities. False positives can lead perf users to request unsupported precise/address sampling; false negatives hide useful sampling support.
- Repetitive generated descriptions in many `OCR.*` records are not just prose noise: `BriefDescription` still becomes user-visible generated data.
- `LONGEST_LAT_CACHE.*` carries `Errata` `SKL057`; dropping it would remove spec-update context from generated descriptions.
- Counter constraints are consistently `0,1,2,3` in complete records here. Any exception should be reviewed as intentional hardware-specific behavior.

## Unresolved Cross-Chunk References

- Lines 6668-6676 start `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.HITM_OTHER_CORE` but omit its closing fields and object terminator. The rest of that event begins in the next chunk.
- The remaining deprecated `OFFCORE_RESPONSE.ALL_PF_DATA_RD.*` aliases, later offcore-response groups, and the closing JSON array are after this chunk.
- Complete-file validation, duplicate detection, and stable sort expectations require the second half of `cache.json`.
- CPU model selection for this file depends on x86 mapfile entries outside this source chunk.
- The precise interpretation of offcore `MSRValue` filter bits cannot be reconstructed from this JSON alone; it requires Intel offcore-response MSR documentation or the upstream generation source.
