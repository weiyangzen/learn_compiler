# Chunk Research: chunk_be2527f03051_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cache.json`
Line range: 1-5352

## Scope

This chunk is the opening slice of the Emerald Rapids x86 perf PMU event catalog for uncore cache/CHA events. It begins the top-level JSON array and contains event descriptor objects for Intel CHA uncore counters. The file is data, not executable code: it has no functions, classes, includes, imports, or local helper definitions.

The requested range covers the array prefix from the first `UNC_CHA_BYPASS_CHA_IMC.*` events through the beginning of `UNC_CHA_TOR_INSERTS.MMCFG`. The source file has 7,547 total lines, so this 1-5352 range is a partial-file chunk. Within the requested lines there are 502 visible `EventName` entries and 501 completed JSON objects; the final visible object starts at the end of the chunk and continues beyond line 5352.

## APIs And Data Defined

The public interface of this chunk is the perf PMU JSON schema consumed by `tools/perf/pmu-events/jevents.py` and then exposed through generated `pmu-events.c` tables, `perf list`, metric/event lookup, and perf PMU parsing. Visible fields include:

- `EventName`: symbolic perf event names such as `UNC_CHA_LLC_LOOKUP.DATA_READ_MISS` and `UNC_CHA_TOR_INSERTS.IA_MISS_DRD_REMOTE`.
- `EventCode`: hexadecimal event selector values. The largest visible family is `0x35` for `UNC_CHA_TOR_INSERTS.*`, followed by `0x34` for `UNC_CHA_LLC_LOOKUP.*`.
- `UMask`: subevent or extended unit-mask selectors. Most entries have it, but some aggregate/filter-style descriptors do not expose a `UMask` in this chunk.
- `Unit`: `CHA` for all complete visible objects; `jevents.py` maps unknown/non-special units to an uncore PMU name shaped like `uncore_<unit lower>`, so these become `uncore_cha` events in generated perf data.
- `Counter`: consistently `0,1,2,3` in visible entries, indicating the CHA counters that can count these events.
- `PerPkg`: consistently `1` for every visible event object start, so generated metadata marks these as package-scoped.
- `Experimental`: present on 424 visible event objects, so downstream tooling can mark or filter experimental events.
- `BriefDescription` and `PublicDescription`: user-facing summaries surfaced by perf listing and Python bindings.

Visible event-family coverage by prefix:

- `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_CLOCKTICKS`, and `UNC_CHA_CMS_CLOCKTICKS`: bypass/clock events.
- `UNC_CHA_CORE_SNP`, `UNC_CHA_SNOOPS_SENT`, `UNC_CHA_SNOOP_RESP`, `UNC_CHA_SNOOP_RESP_LOCAL`, and `UNC_CHA_SNOOP_RSP_MISC`: core snoop issue/response accounting.
- `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_DIR_LOOKUP`, and `UNC_CHA_DIR_UPDATE`: directory, HA suppression, and direct-GO behavior.
- `UNC_CHA_HITME_*`: HITME lookup, hit, miss, and update paths.
- `UNC_CHA_IMC_READS_COUNT` and `UNC_CHA_IMC_WRITES_COUNT`: iMC read/write accounting.
- `UNC_CHA_LLC_LOOKUP` and `UNC_CHA_LLC_VICTIMS`: LLC lookup/victim event variants split by request type, cache state, local/remote homing, prefetch/demand, and miss conditions.
- `UNC_CHA_MISC`, `UNC_CHA_OSB`, `UNC_CHA_PMM_*`, `UNC_CHA_READ_NO_CREDITS`, and `UNC_CHA_REQUESTS`: miscellaneous coherence, OSB, PMM/memory-mode/QoS, credit, and request-class counters.
- `UNC_CHA_RxC_*`: receive-crossbar insert, reject, retry, and occupancy counters across IPQ/IRQ/ISMQ/PRQ/RRQ/WBQ/other request queues.
- `UNC_CHA_TOR_INSERTS`: starts at line 3693 and dominates the latter part of this chunk with 159 visible event names, including all/local/remote/IA/IO, hit/miss, CXL, DDR, PMM, read, write, RFO, prefetch, WCIL/WIL, and opcode/category filters.

## Control Flow

There is no runtime control flow inside the JSON itself. Control flow is external and data-driven:

1. The perf build runs the PMU event generator over files under `tools/perf/pmu-events/arch/x86`.
2. `arch/x86/mapfile.csv` maps Emerald Rapids model `GenuineIntel-6-CF` to the `emeraldrapids` event directory.
3. `jevents.py` parses each JSON object, lowercases `EventName`, canonicalizes selector values, maps `Unit: "CHA"` to the uncore PMU name, preserves descriptions, and records flags such as `PerPkg` and `Experimental`.
4. Generated PMU event tables are compiled into perf.
5. At runtime, perf commands select the Emerald Rapids table based on CPU model and expose these events for listing, parsing, counting, and documentation output.

The chunk therefore drives perf behavior through metadata lookup rather than direct branches or calls. Incorrect data changes which events users can request and which hardware selector/umask values perf programs into CHA counters.

## State And Data Effects

The chunk has no mutable program state and performs no direct reads or writes. Its state effect is declarative:

- It contributes package-scoped CHA event records to generated perf tables.
- It defines the event selector, unit-mask, counter eligibility, PMU unit, and descriptions used by perf user interfaces and event parser paths.
- It marks many events experimental, which can propagate into metric/event display decisions and derived metric validation.
- All complete visible records target `Unit: "CHA"`, so they are scoped to uncore CHA PMUs rather than core PMUs.
- Descriptions encode hardware semantics for cache lookup, snoop, TOR, request queue, memory target, and CXL/DDR/PMM distinctions; downstream code treats these mostly as strings, but users rely on them for correct event selection.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary generator dependency. It parses fields visible in this chunk, including `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Experimental`, and related optional metadata.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps `GenuineIntel-6-CF` to the `emeraldrapids` directory, making this file part of the Emerald Rapids event set.
- Generated `pmu-events.c` and `pmu-events/pmu-events.h` are consumed by `tools/perf/util/pmu.c`, `tools/perf/util/pmu.h`, `tools/perf/util/metricgroup.h`, perf tests, and `builtin-list.c`.
- `builtin-list.c` prints `EventName`, `BriefDescription`, and `PublicDescription`, so field spelling and escaping in this JSON affect user-visible `perf list` output.
- `tools/perf/pmu-events/metric.py` scans JSON event names and `Experimental` flags when validating metric expressions and experimental-event usage.
- The schema is shared with adjacent PMU JSON files in the same architecture tree; this chunk relies on the broader perf PMU event schema rather than defining a local schema.

## Risks

- The chunk is not valid standalone JSON because the top-level array and final object are incomplete within lines 1-5352. Any chunk-level validator must parse it with boundary awareness or use the full source file.
- `UNC_CHA_TOR_INSERTS.*` uses many large extended `UMask` values such as multi-byte/bitfield encodings. Truncation, decimal conversion, or width loss would silently program the wrong event.
- Some descriptors intentionally omit `UMask`; tooling must tolerate optional fields instead of assuming every event has a unit mask.
- `EventName` uniqueness is critical after `jevents.py` lowercases names. Case-only duplicates or accidental duplicate suffixes would collide in generated lookup tables.
- `Experimental: "1"` appears on most but not all events in the same families. Bulk edits can accidentally change exposure/validation semantics for only part of a family.
- The repeated TOR insert descriptions are similar, while the `UMask` values differ heavily. Copy/paste errors in descriptions or masks would be hard to detect by syntax checks.
- Because all visible entries are `PerPkg: "1"` and `Unit: "CHA"`, a wrong unit or package flag on one object could make perf aggregate or bind the event incorrectly.
- The final visible `UNC_CHA_TOR_INSERTS.MMCFG` object is cut before its `Unit`, possible `UMask`, and closing delimiter, so this chunk alone cannot confirm its complete schema.

## Unresolved Cross-Chunk References

- The top-level JSON array starts in this chunk but closes after this chunk.
- The `UNC_CHA_TOR_INSERTS` family begins here and continues into the next chunk. This chunk ends at line 5352 in the middle of `UNC_CHA_TOR_INSERTS.MMCFG`; line 5353 and later contain the continuation.
- Whole-file validation must verify all 7,547 lines together, including commas around the chunk boundary and final array closure.
- Any merged report should combine this chunk's TOR insert prefix with later `UNC_CHA_TOR_INSERTS.*` entries to avoid treating the family as complete at `MMCFG`.
- Downstream generated-code effects cannot be fully assessed from this chunk alone because later chunks may define additional event families, aliases, or descriptions in the same JSON array.
