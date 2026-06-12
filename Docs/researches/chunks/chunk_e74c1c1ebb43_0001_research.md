# Chunk Research: chunk_e74c1c1ebb43_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`
Line range: 1-5336

## Scope

This chunk is the first segment of a 7,315-line Sapphire Rapids uncore cache PMU event JSON file. It begins the top-level JSON array and contains 501 visible `EventName` entries through `UNC_CHA_TOR_INSERTS.PMM`, although the final visible object continues past line 5336 with its closing `Unit` field and object terminator on later lines.

The content is declarative event metadata rather than executable code. Its API surface is the JSON schema consumed by Linux perf's PMU event generation tooling, especially `tools/perf/pmu-events/jevents.py`, which converts JSON event objects into generated C event tables, and metric validation code such as `tools/perf/pmu-events/metric.py`, which loads event names and marks experimental events.

## Data/API Contract

Each event object in this chunk describes one uncore CHA event or subevent. The dominant schema fields are:

- `EventName`: perf-visible symbolic name, generally uppercase and namespaced as `UNC_CHA_<family>.<subevent>`.
- `EventCode`: raw event selector, written as a hex string.
- `UMask`: optional mask or extended mask, also encoded as a string. Some events intentionally omit `UMask`, leaving only the event selector or a parser-provided default.
- `BriefDescription`: short display text used by perf list-style output.
- `PublicDescription`: longer user-facing description; present in 423 of the 501 visible events.
- `Counter`: `"0,1,2,3"` for all visible entries, indicating usable CHA counters.
- `Unit`: `"CHA"` for all complete visible entries, which `jevents.py` maps to the generated PMU name `uncore_cha`.
- `PerPkg`: `"1"` for all visible entries, marking package-level aggregation.
- `Experimental`: present as `"1"` on most visible non-clocktick entries; downstream metric validation records these names in the experimental-event set.

The parser-side contract visible from `jevents.py` is important: `EventCode` becomes `event=<value>`, `UMask` becomes `umask=<value>` when present and nonzero, `Unit` selects the PMU, `BriefDescription` and `PublicDescription` become short and long descriptions, and `PerPkg` is carried into generated event metadata. No `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `MSRIndex`, or derived metric fields are visible in this chunk.

## Event Families Covered

The chunk is entirely CHA uncore-cache metadata. Visible families include:

- Bypass and clocks: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_CLOCKTICKS`, and `UNC_CHA_CMS_CLOCKTICKS`.
- Coherence and directory behavior: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_EGRESS_ORDERING`, and `UNC_CHA_DISTRESS_ASSERTED`.
- HitMe cache tracking: `UNC_CHA_HITME_LOOKUP`, `UNC_CHA_HITME_HIT`, `UNC_CHA_HITME_MISS`, and `UNC_CHA_HITME_UPDATE`.
- iMC traffic: `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, and read-credit pressure events under `UNC_CHA_READ_NO_CREDITS`.
- LLC and snoop-filter activity: `UNC_CHA_LLC_LOOKUP` and `UNC_CHA_LLC_VICTIMS`, including MESF state filters, local/remote filters, demand/prefetch/RFO/code/data/read/write breakdowns, and miss/all/hit-oriented aggregate masks.
- PMM and memory-mode behavior: `UNC_CHA_PMM_MEMMODE_NM_INVITOX`, `UNC_CHA_PMM_MEMMODE_NM_SETCONFLICTS`, `UNC_CHA_PMM_MEMMODE_NM_SETCONFLICTS2`, `UNC_CHA_PMM_QOS`, and `UNC_CHA_PMM_QOS_OCCUPANCY`.
- Request and queue pressure: `UNC_CHA_REQUESTS`, `UNC_CHA_RxC_INSERTS`, many `UNC_CHA_RxC_*_REJECT` and `UNC_CHA_RxC_*_RETRY` families, and `UNC_CHA_RxC_OCCUPANCY`.
- Snoop traffic and responses: `UNC_CHA_SNOOPS_SENT`, `UNC_CHA_SNOOP_RESP`, `UNC_CHA_SNOOP_RESP_LOCAL`, and `UNC_CHA_SNOOP_RSP_MISC`.
- TOR insert classifications: the largest visible family, `UNC_CHA_TOR_INSERTS`, starts at line 3693 and has 158 visible entries by line 5336. It covers all, DDR, hit/miss, eviction, IA, IO, IRQ/IPQ, local/remote, PMM, CXL accelerator, opcode-match, memory target, transaction type, and LLC-hit/miss combinations.

## Control Flow and Consumption

There is no runtime branch or function flow in the JSON file itself. The practical control flow is external:

1. `jevents.py` loads this file as part of the Sapphire Rapids PMU event directory.
2. Each JSON object is constructed into a `JsonEvent`.
3. `Unit: "CHA"` is canonicalized to `uncore_cha`.
4. `EventCode` is parsed into the base raw config selector.
5. Optional fields such as `UMask` are appended to the encoded event string when present and nonzero.
6. Descriptions, package aggregation, metric fields if any, and experimental/deprecated markers are stored into generated event metadata.
7. The generated tables are compiled into perf and surfaced by commands that list or select PMU events.

Because the object order groups many subevents by shared `EventCode`, perf users can choose named subevents without hand-writing raw event/umask encodings. The file does not itself enforce mutual exclusion, event grouping, counter scheduling, or formula derivation; those concerns are handled by perf and the PMU driver/runtime.

## State and Encodings

The main state encoded here is hardware-event identity and filtering state:

- Repeated `EventCode` values define hardware families, while subevents vary by `UMask`.
- Some `UMask` values are small bitmasks such as `0x1`, `0x2`, or `0xf2`; many TOR insert entries use wide extended masks such as `0xc817fe01` or `0x10c8078201`.
- Subevent names encode dimensions such as requester (`IA`, `IO`), source/locality (`LOCAL`, `REMOTE`), outcome (`HIT`, `MISS`), transaction (`DRD`, `RFO`, `ITOM`, `WCIL`, `PCIRDCUR`), memory target (`DDR`, `PMM`, `CXL_ACC`), and cache/coherence state (`E`, `S`, `M`, `MESF`, `SF_*`).
- All visible complete entries target CHA counters `0,1,2,3` and package aggregation via `PerPkg`.
- `Experimental: "1"` is common, so downstream tools may present many of these as experimental rather than stable public counters.

## Dependencies

This data depends on the Linux perf PMU-events pipeline and its expected JSON keys. Key visible consumers/dependencies include:

- `sources/linux/tools/perf/pmu-events/jevents.py`, which parses these JSON objects and emits generated C data.
- `sources/linux/tools/perf/pmu-events/metric.py`, which loads event names, PMU units, and experimental status for metric validation.
- Generated perf PMU event tables included through `tools/perf/pmu-events/pmu-events.h`.
- Perf runtime PMU lookup and formatting code under `tools/perf/util/pmu.c` and list output under `tools/perf/builtin-list.c`.
- Sapphire Rapids model mapping outside this chunk, which must select the `arch/x86/sapphirerapids` event directory for the right CPU model.

The chunk has no local includes, function calls, imports, or build logic. Its dependency is schema compatibility and semantic consistency with the kernel/perf PMU descriptions for Intel Sapphire Rapids CHA uncore counters.

## Risks and Edge Cases

- The requested chunk ends mid-object. Line 5336 includes `PublicDescription` for `UNC_CHA_TOR_INSERTS.PMM`; the `Unit` field and object close are on subsequent lines. A chunk-only parser would fail unless it is boundary-aware.
- Some visible events omit `UMask`, including several `_F`, selector-style, or generic filters such as `ANY_F`, `LOCAL_F`, `MATCH_OPC`, and `PMM`. In `jevents.py`, missing `UMask` means no `umask=` term is appended. This may be intentional, but it is a semantic risk if a mask was expected.
- Descriptions are highly repetitive and sometimes less precise than names. For example, several TOR insert records reuse broad text, and the visible `UNC_CHA_TOR_INSERTS.PMM` brief says `PMM Access` while its public description says `PM Access`.
- The data contains many wide extended masks. Any consumer assuming narrow 8-bit umasks would mishandle TOR insert and CXL accelerator entries.
- Event names are lowercased by `jevents.py` for generated names, while metric validation records original names. Cross-tool comparisons need to account for casing conventions.
- Because most entries are marked experimental, downstream users may treat these counters as less stable. Tests or tooling that expect only non-experimental events could skip much of this chunk.
- Repeated `EventCode` values with many subevents are expected, not duplicates. Duplicate detection must consider the full event name and encoded event string, not `EventCode` alone.

## Unresolved Cross-Chunk References

- `UNC_CHA_TOR_INSERTS.PMM` begins in this chunk but closes after line 5336. The next chunk must include line 5337 and the object terminator to complete it.
- The `UNC_CHA_TOR_INSERTS` family continues past this chunk with additional subevents such as `PREMORPH_OPC` and `PRQ_IOSF`, so whole-family summaries require later chunks.
- The top-level JSON array opened at line 1 is not closed in this chunk; full-file validity depends on later chunks.
- CPU model selection, mapfile integration, generated table output, and any metric definitions that refer to these event names are outside this chunk.
