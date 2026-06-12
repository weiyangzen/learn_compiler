# Chunk Research: chunk_b89d8c977bdb_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 1-5371

## Scope

This chunk is the opening portion of the Ice Lake Xeon uncore-cache PMU event JSON table used by Linux perf. It starts the top-level JSON array and contains 499 complete event objects plus the beginning of one additional object. Every complete event in this line range has `Unit: "CHA"`, so the visible records describe uncore caching/home-agent events for the CHA PMU.

The data is declarative. There are no C functions, structs, classes, or executable statements in this source chunk. Its effective API is the perf PMU event JSON schema consumed by `tools/perf/pmu-events/jevents.py` and exposed later through generated `struct pmu_event` tables.

## APIs And Data Defined

- Event records define perf-visible event names in `EventName`, mostly under the `UNC_CHA_*` namespace. `jevents.py` lowercases these names when building `struct pmu_event.name`.
- Hardware encoding fields are primarily `EventCode` and `UMask`. For generated perf events, `jevents.py` turns these into strings such as `event=<code>,umask=<mask>`. `UNC_CHA_CLOCKTICKS` is visible without an `EventCode`, which makes the generator's default event code path relevant for this record.
- `Counter: "0,1,2,3"` appears on every complete object in this chunk and documents valid CHA counter slots for the event.
- `Unit: "CHA"` maps through `jevents.py` to PMU name `uncore_cha`.
- `PerPkg: "1"` appears on every complete object, marking these events as package-scoped in the generated table.
- `Experimental: "1"` is present on 483 of the 499 complete objects. This field is preserved in the JSON source but is not part of the current `struct pmu_event` output attributes in the visible generator code.
- `Deprecated: "1"` is present on 20 complete objects. The generator carries this into `struct pmu_event.deprecated`, and `perf list -j` can print it back as `Deprecated`.
- Descriptive fields are split between `BriefDescription` and `PublicDescription`. The generator maps these to short and long descriptions, trimming trailing punctuation and avoiding duplicate long descriptions.

Major complete event families in this chunk:

- Deprecated 2LM aliases: `UNC_CHA_2LM_NM_INVITOX`, `UNC_CHA_2LM_NM_SETCONFLICTS`, and `UNC_CHA_2LM_NM_SETCONFLICTS2` point users to newer `UNC_CHA_PMM_MEMMODE_*` events.
- CMS credit accounting: `UNC_CHA_AG0_*` and `UNC_CHA_AG1_*` record AD/BL credit acquired and occupancy states for transgress IDs 0-10.
- Basic CHA and CMS timing: `UNC_CHA_CLOCKTICKS` and `UNC_CHA_CMS_CLOCKTICKS`.
- Snoop and request categories: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_REQUESTS`, and `UNC_CHA_READ_NO_CREDITS`.
- Directory, HITME, and PMM state: `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_HITME_*`, `UNC_CHA_PMM_MEMMODE_*`, `UNC_CHA_PMM_QOS`, and `UNC_CHA_PMM_QOS_OCCUPANCY`.
- LLC behavior: `UNC_CHA_LLC_LOOKUP` and `UNC_CHA_LLC_VICTIMS`, with many lookup submasks for data read/code read, local/remote/near-memory/not-near-memory, and cache-state outcomes.
- Ring and pipeline pressure: horizontal/vertical ring in-use, bounce, sink-starved, source-throttle, bypass, distress, egress ordering, OSB, and `UNC_CHA_PIPE_REJECT`.
- RxC queue activity: inserts, occupancy, rejects, and retries for IPQ, IRQ, ISMQ, PRQ, request queue, RRQ, OTHER, and the beginning of WBQ reject families.

## Control Flow

There is no runtime control flow inside this JSON chunk. The relevant build-time and runtime flow is external:

1. `jevents.py` loads this file with Python `json.load()`.
2. Each JSON dictionary is converted into a `JsonEvent`.
3. `JsonEvent` normalizes the event name, maps `Unit: "CHA"` to `uncore_cha`, converts `EventCode` plus nonzero `UMask` into a perf event encoding string, and copies `PerPkg` and `Deprecated`.
4. Generated compact PMU event tables are emitted into perf's generated PMU event C source.
5. perf lookup and display paths use those generated tables for commands such as event lookup and `perf list`.

The order of objects in this file is not the final display/search order by itself. The generator later sorts pending events by PMU and event name before writing table entries.

## State And Data Effects

- This chunk has no mutable program state and performs no direct hardware access.
- Its data affects generated perf metadata for the Ice Lake Xeon model directory. Runtime state changes happen only when users select these generated event encodings and perf programs the matching uncore CHA PMU counters.
- All complete records in this chunk target package-level CHA PMU state through `PerPkg: "1"` and `Unit: "CHA"`.
- Several event groups encode the same `EventCode` with different `UMask` values, creating named subevents over one hardware event select. Correct interpretation depends on preserving each event-name-to-mask pairing.
- Deprecated aliases preserve backward-compatible event names while steering users to newer PMM names in their descriptions.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary generator dependency. It defines how `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Deprecated`, and related fields become compact generated event records.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines the generated `struct pmu_event` fields that receive this metadata.
- `sources/linux/tools/perf/builtin-list.c` can print generated event metadata back to users, including event names, descriptions, units, and deprecation state.
- The Ice Lake Xeon PMU model directory also contains adjacent event files such as `cache.json`, `memory.json`, `uncore-interconnect.json`, `uncore-memory.json`, and `uncore-power.json`; this file contributes only the uncore-cache/CHA portion.
- Hardware correctness depends on Intel Ice Lake Xeon uncore PMU definitions matching these event select and unit-mask values.

## Risks And Edge Cases

- The requested chunk boundary cuts through a JSON object. Lines 5368-5371 start `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY`, but its `EventName`, descriptions, `UMask`, `Unit`, closing brace, and following comma continue after line 5371. This line range is not independently parseable JSON.
- `UNC_CHA_CLOCKTICKS` has no visible `EventCode`; because `jevents.py` defaults missing `EventCode` to `event=0`, this is either intentional for this PMU or depends on special handling outside this data file.
- `Experimental` appears frequently but is not in the visible generated `struct pmu_event` attributes. Users of generated perf metadata may not see that distinction unless another path consumes it.
- Many families rely on repeated `EventCode` values with different `UMask` values. A copied or mistyped mask would compile and load but report the wrong hardware condition.
- Deprecated 2LM aliases and newer PMM names coexist in the same chunk. Tooling or documentation that filters deprecated events must preserve the newer replacements.
- Some descriptions appear mechanically generated and include inconsistencies, for example the `UNC_CHA_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` brief descriptions say transgress 4 and 5 while their event names and masks indicate 6 and 7.
- The final visible object in the chunk is incomplete, so any per-chunk validator must either read beyond the requested range or explicitly tolerate a partial object at the boundary.

## Unresolved Cross-Chunk References

- The `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object starts at line 5368 and completes after this chunk. The rest of the WBQ1 reject set, including `LLC_VICTIM`, `PA_MATCH`, `SF_VICTIM`, and `VICTIM`, is also outside this range.
- Later chunks continue the same top-level JSON array with additional CHA event families, beginning with RxR busy/starved and bypass events immediately after the WBQ reject records.
- The closing `]` for the JSON array is outside this chunk, so whole-file syntax validity can only be established with the remaining line ranges.
- Full model behavior requires merging this chunk with the rest of `uncore-cache.json` and the other Ice Lake Xeon PMU event JSON files in the same directory.
- The actual generated C output is not present in this chunk; it is produced by the perf build using `jevents.py`.
