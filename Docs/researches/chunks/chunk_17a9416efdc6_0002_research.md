# Chunk Research: chunk_17a9416efdc6_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-cache.json`
Line range: 5353-7547

## Scope

This chunk is the final slice of the Emerald Rapids x86 uncore cache PMU event JSON. It is data-only: a JSON array of event descriptor objects consumed by perf's `pmu-events` generation pipeline. The file ends at line 7547, so this chunk also contains the closing `]`.

The range starts mid-object at line 5353 with only the `"Unit": "CHA"` field for the preceding `UNC_CHA_TOR_INSERTS.MMCFG` event. The first complete event object in this chunk is `UNC_CHA_TOR_INSERTS.MMIO` beginning at line 5355. Within the range there are 207 visible `EventName` fields, plus the carry-in `Unit` field from the previous chunk.

## APIs And Data Defined

The exported API surface is the set of perf event aliases generated from these JSON objects. `tools/perf/pmu-events/jevents.py` lowercases `EventName`, maps `Unit: "CHA"` to PMU name `uncore_cha`, and builds perf event term strings from fields such as `EventCode`, `UMask`, `PortMask`, `FCMask`, and descriptions. These aliases become entries in generated `pmu-events.c` and are later exposed to users as symbolic events.

Visible event families:

- `UNC_CHA_TOR_INSERTS.*`: 19 visible event names, all using `EventCode: "0x35"` and `Counter: "0,1,2,3"`. This is the tail of the TOR insert family and covers MMIO, NearMem/non-coherent/not-NearMem/PMM filters, opcode and premorphed-opcode match placeholders, PRQ, remote target/snoop/request filters, RRQ CXL-expander miss opcode variants, and WBQ.
- `UNC_CHA_TOR_OCCUPANCY.*`: 174 event names, all using `EventCode: "0x36"` and `Counter: "0"`. This is the dominant family in the chunk. It measures cycle-by-cycle TOR valid-entry occupancy qualified by source, hit/miss state, opcode, memory target, CXL target, locality, IO path, interrupt path, and queue/request class.
- `UNC_CHA_WB_PUSH_MTOI.*`: 2 events using `EventCode: "0x56"` for WbPushMtoI pushed to LLC versus memory.
- `UNC_CHA_WRITE_NO_CREDITS.MC0` through `.MC5`: 6 events using `EventCode: "0x5a"` and `UMask` bits `0x1` through `0x20` to filter memory-controller write-credit starvation.
- `UNC_CHA_XPT_PREF.*`: 6 events using `EventCode: "0x6f"` for XPT prefetch sends and drops on two apparent lanes, with no-credit and conflict reasons.

Common fields in the range:

- `Unit` is always `CHA`, so generated PMU aliases target `uncore_cha`.
- `PerPkg: "1"` is present on all complete visible events, marking package-level aggregation semantics for perf.
- `Experimental: "1"` is present on most but not all events; 157 `Experimental` fields are visible in the line range.
- `UMask` appears on 186 visible lines. Some generic qualifiers omit `UMask`, meaning the generated event string may contain only `event=...` unless another qualifier is present.
- `PortMask` appears on 20 lines and is emitted by `jevents.py` as `ch_mask=...` when nonzero. Several local-only variants carry `PortMask: "0x000"` or `"0x00000000"`, which `jevents.py` treats as zero and omits from the generated event term string.
- `FCMask` appears on 4 lines and is emitted as `fc_mask=...` only when nonzero.

## Control Flow

There is no executable control flow in this JSON file. The meaningful processing flow is external:

1. The perf build walks `tools/perf/pmu-events/arch`, finds this `.json` file, and parses it through `pmu-events/jevents.py`.
2. Each object is converted into a `JsonEvent`: `EventCode` becomes `event=...`, `UMask` becomes `umask=...`, `PortMask` becomes `ch_mask=...`, `FCMask` becomes `fc_mask=...`, and `Unit: "CHA"` becomes `uncore_cha`.
3. Generated compact PMU event tables are emitted into `pmu-events.c`, compiled into perf, and selected at runtime through the x86 CPU/model map.
4. At runtime, perf resolves user-provided event names to generated aliases and programs the corresponding uncore CHA PMU events.

The ordering inside the chunk is declarative but still useful: families are grouped by base `EventCode`, and many related qualifiers share the same base code with different masks.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes. Its effects occur when perf consumes the generated tables:

- TOR insert events count successful inserts into the CHA Table of Requests for selected request classes.
- TOR occupancy events accumulate the number of matching valid TOR entries each cycle, not just event occurrences. This makes their interpretation dependent on duration and occupancy, and the `Counter: "0"` constraint indicates narrower counter availability than insertion events.
- WbPushMtoI events distinguish whether modified-to-invalid writeback pushes can be satisfied by LLC or must go to memory.
- Write-no-credit events expose CHA-to-iMC write-credit pressure per memory controller.
- XPT prefetch events expose prefetch sends and drop reasons related to egress credits or AD CMS write-port contention.

Many masks encode multiple hardware dimensions at once: source (`IA`, `IO`, remote), transaction opcode (`DRD`, `RFO`, `ITOM`, `WCIL`, `PCIRDCUR`, `CLFLUSH`), result (`HIT`, `MISS`), memory target (`DDR`, `PMM`, CXL accelerator, CXL type-3 expander), and locality (`LOCAL`, `REMOTE`). Those bit encodings are hardware PMU contracts rather than logic implemented in this file.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` defines the JSON-to-generated-C conversion. In this chunk, the relevant mappings are `Unit` to PMU name, `EventCode` to `event=`, `UMask` to `umask=`, `PortMask` to `ch_mask=`, `FCMask` to `fc_mask=`, and `PerPkg` to the generated event metadata.
- `sources/linux/tools/perf/pmu-events/README` describes the build pipeline: JSON topic files are converted into `pmu-events.c`, compiled into perf, and used at runtime as symbolic PMU aliases.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` must map Emerald Rapids CPU identifiers to this model directory for these aliases to be selected on matching systems.
- Runtime lookup and PMU matching are handled by perf code under `sources/linux/tools/perf/util`, including PMU alias structures and uncore PMU name matching.
- The event semantics depend on Intel Emerald Rapids uncore CHA PMU hardware. The JSON supplies event encodings and descriptions, but does not define the meaning of each mask bit.

## Risks And Invariants

- JSON validity is a file-level invariant. Because this chunk contains the closing `]`, trailing commas or malformed objects here can break the entire `uncore-cache.json` parse.
- Line 5353 is not a complete object boundary. Chunk-local tooling must not treat the first line as a standalone event.
- `EventName` stability matters. Users, scripts, metrics, and documentation may refer to these aliases directly; renaming an event is an API break even if the raw `EventCode`/`UMask` stays the same.
- `EventCode`/`UMask`/`PortMask`/`FCMask` values are hardware encodings. A syntactically valid edit can silently program the wrong CHA qualifier.
- `Counter` constraints are meaningful. TOR occupancy uses only counter `0`, while inserts, write-credit, writeback-push, and XPT prefetch events allow counters `0,1,2,3`; broadening or narrowing this string changes scheduling behavior in perf.
- Zero-valued `PortMask` and `FCMask` entries are intentionally present on some CXL/local events but are omitted by `jevents.py` when producing event terms. This means their descriptive role may exceed their generated term contribution.
- Several events are duplicated semantically with different names, such as `REM_SNPS` and `SNPS_FROM_REM` sharing `UMask: "0xc001ff08"`. Removing apparent duplicates could break compatibility aliases.
- Some `PublicDescription` strings contain rough generated text, such as trailing `"T"` fragments in many TOR occupancy descriptions and `PM Access` for the PMM insert event. These are user-visible descriptions after generation.
- `Experimental: "1"` is metadata, not an enforcement mechanism. Consumers should not assume experimental events are hidden or unavailable unless perf display policy says so.

## Unresolved Cross-Chunk References

- The `UNC_CHA_TOR_INSERTS.MMCFG` object begins before line 5353. This chunk only sees its final `Unit` field.
- Earlier `UNC_CHA_TOR_INSERTS.*` aliases, including `ALL`, `DDR`, `EVICT`, `HIT`, `IA`, `IO`, locality, miss, and other opcode/source variants, are in the previous chunk and are needed for the full insert-family picture.
- Full hardware interpretation of the extended `UMask` values is not present in this JSON. The chunk exposes masks such as `0x20e87e8240`, `0x10c0018101`, and `0xc8...` forms, but the bitfield definitions must come from Intel uncore PMU documentation or related perf knowledge.
- The generated C table name and CPU selection path depend on surrounding directory processing and `arch/x86/mapfile.csv`, not on this chunk alone.
- There are no later lines in this source file after line 7547; remaining unresolved context is therefore upstream in earlier chunks and external perf/hardware documentation, not a following chunk of this file.
