# Chunk Research: chunk_af532fe5d922_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 5914-12894

## Scope

This chunk is a large middle-to-end slice of the Skylake-X uncore cache PMU event catalog used by `tools/perf/pmu-events`. The file is a JSON array of event description objects, not executable code. This range overlaps 640 event objects: 638 complete objects plus two boundary-cut objects. The chunk starts inside `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0` with only its `UMask` and `Unit` fields visible, then continues through CHA vertical egress, UPI credits, ring usage, XSNP responses, legacy `UNC_C_*` aliases, and a very large deprecated `UNC_H_*` alias block. It ends inside the deprecated `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object after its `EventCode` field.

The whole source file validates as JSON, but the requested line range alone is not a standalone JSON document because the first and last objects are partial.

## APIs And Data Defined

The exported API surface is the set of symbolic perf event aliases encoded by `EventName`. `jevents.py` lowercases each `EventName`, converts `EventCode` plus nonzero `UMask` into an event encoding string such as `event=0x93,umask=0x40`, maps `Unit: "CHA"` through `unit_to_pmu()`, and carries description/status fields into generated `pmu-events.c` tables.

Fields visible in this chunk include:

- `EventName`: the symbolic alias users can pass to perf, after lowercasing in generated tables.
- `EventCode` and `UMask`: the raw uncore event selector and unit mask that become perf config terms.
- `Unit: "CHA"`: all visible events target the CHA uncore PMU.
- `Counter: "0,1,2,3"`: events are described as usable on CHA counters 0 through 3.
- `PerPkg: "1"`: package-level aggregation metadata.
- `Experimental: "1"`: present on most visible records, marking the events as experimental in generated metadata.
- `Deprecated: "1"`: present on the `UNC_C_*` and `UNC_H_*` legacy aliases in this chunk.
- `BriefDescription` and, for non-deprecated/newer CHA records, many `PublicDescription` strings.

Major complete or mostly complete event families visible here:

- `UNC_CHA_TxR_VERT_*`: CHA Common Mesh Stop vertical egress events for inserts, nacks, occupancy, starvation, and cycles-not-empty, split by AD/AK/BL rings and agent 0/1 plus IV.
- `UNC_CHA_UPI_CREDITS_ACQUIRED` and `UNC_CHA_UPI_CREDIT_OCCUPANCY`: UPI virtual-network credit acquisition and occupancy for AD request/response, BL NCB/NCS/RSP/WB, VN0, and VNA groups.
- `UNC_CHA_VERT_RING_*_IN_USE`: vertical ring AD/AK/BL/IV in-use events split by up/down and even/odd where applicable.
- `UNC_CHA_WB_PUSH_MTOI`, `UNC_CHA_WRITE_NO_CREDITS`, and `UNC_CHA_XSNP_RESP`: writeback, write-credit stall, and cross-snoop response events.
- `UNC_C_*`: deprecated compact legacy aliases for clock, LLC lookup/victims, TOR inserts/occupancy, and ring/source-throttle style events.
- `UNC_H_*`: deprecated legacy aliases covering transgress credit acquisition/occupancy, core snoop/PMA, directory, egress ordering, HITME, horizontal/vertical ring traffic, IMC reads/writes, IODC, request classes, RxC reject/retry/occupancy, RxR traffic, snoops, TxR horizontal/vertical traffic, no-credit stalls, writebacks, write/read no-credit events, and XSNP responses.

The range contains many repeated event families where the same `EventCode` is reused with different `UMask` values to select sub-events. Examples include `UNC_CHA_XSNP_RESP` and deprecated `UNC_H_XSNP_RESP` using `EventCode: "0x32"` with masks for requester class and response type, and TxR/RxC families using adjacent event codes to distinguish inserts, occupancy, nacks/rejects, cycles-full, cycles-not-empty, and starvation.

## Control Flow

There is no runtime control flow inside this JSON chunk. The only sequencing is table order inside the `uncore-cache.json` array.

The indirect build/runtime flow is:

1. `tools/perf/pmu-events/jevents.py` traverses architecture JSON files under `tools/perf/pmu-events/arch`.
2. Each event object is parsed into a generated `pmu_event` table entry. `EventCode` initializes `event=...`; nonzero `UMask` appends `umask=...`; `Unit` selects the PMU string; descriptions and flags are copied into generated compact string data.
3. The generated `pmu-events.c` is compiled into perf.
4. At runtime, perf matches the CPU to its events table, builds aliases, and allows users to refer to these events by symbolic name instead of raw event selector/mask values.
5. `perf list` and related code expose descriptions, deprecated status, and event encodings from the generated tables.

The deprecated aliases in this chunk do not redirect at runtime by themselves; their descriptions document the replacement event names. The alias entries still carry their own `EventCode`/`UMask` values.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its state effect is through generated perf metadata.

At runtime, using one of these aliases programs CHA uncore PMU counters with the encoded event selector and mask. The measured hardware state includes:

- CMS/transgress egress queue allocation, occupancy, nack, starvation, full, and non-empty behavior.
- UPI credit availability and virtual-network credit occupancy.
- Horizontal and vertical mesh/ring utilization for AD, AK, BL, and IV traffic.
- CHA request, response, snoop, HITME, directory, IODC, TOR, LLC, snoop filter, IMC read/write, and cross-snoop response activity.
- No-credit stalls toward memory controller/EDC/SMI destinations and transgress credit classes.

Because all visible records use `Unit: "CHA"` and `PerPkg: "1"`, consumers should treat these as uncore/package-level CHA events rather than core PMU events.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` documents the PMU JSON-to-generated-C pipeline and runtime alias lookup model.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary generator that consumes `EventName`, `BriefDescription`, `PublicDescription`, `Unit`, `PerPkg`, `Deprecated`, `EventCode`, and `UMask`.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines the generated table interfaces used by perf.
- `sources/linux/tools/perf/builtin-list.c` prints event names, deprecated flags, and descriptions from generated metadata.
- `sources/linux/tools/perf/tests/pmu-events.c` validates generated PMU event tables for test data and documents comparison expectations such as missing `PublicDescription` leading to no `long_desc`.
- Adjacent chunks of the same JSON file are required for the partial first and last records and for file-level array syntax.

## Risks And Invariants

- Event aliases are user-facing API. Renaming `EventName` values can break scripts that call `perf stat -e <alias>` or parse `perf list`.
- `EventCode` and `UMask` are hardware contracts. A small numeric edit can silently count a different uncore condition while still producing valid JSON and valid generated C.
- Deprecated records still matter for compatibility. Removing or changing `UNC_C_*` or `UNC_H_*` aliases can break legacy workflows even when replacement `UNC_CHA_*` events exist.
- Replacement references in `BriefDescription` are plain text. There is no schema-level guarantee that the named `UNC_CHA_*` replacement exists or has identical semantics.
- Repeated indexed families are easy to corrupt with copy/paste mistakes: agent 0/1, transgress 0-5, left/right, up/down, even/odd, local/remote, core/evict/ext/any, and response-type suffixes often differ only by a suffix and mask.
- Most event objects share `Counter: "0,1,2,3"`, `PerPkg: "1"`, `Experimental: "1"`, and `Unit: "CHA"`. Bulk edits to those fields would affect a large surface of uncore events.
- Chunk-local parsing is unsafe because the requested range starts and ends inside objects. Any validation or summarization must either use the whole JSON file or account for boundary fragments.
- The legacy `UNC_C_*` and `UNC_H_*` sections intentionally duplicate or alias newer `UNC_CHA_*` semantics with different names; deduplication by raw event code/mask alone could remove compatibility aliases.

## Unresolved Cross-Chunk References

- The first overlapped object begins at line 5906 before this chunk. Lines 5914-5916 only show `UMask: "0x4"` and `Unit: "CHA"` for `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0`; its name, event code, descriptions, and flags are in the previous chunk.
- Earlier `UNC_CHA_TxR_VERT_CYCLES_NE` members such as AD and AK variants are outside this chunk, so the family is incomplete at the start.
- The final overlapped object begins at line 12890 and continues past line 12894. This chunk sees the description, counter, deprecated flag, and `EventCode` for `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`, but its `EventName`, `UMask`, unit, and closing syntax are in the next chunk.
- The remaining deprecated `UNC_H_XSNP_RESP` tail, including `EXT_RSPS_FWDM` and `EXT_RSP_HITFSE`, is outside the requested range.
- The authoritative hardware meaning of CHA ring names, response classes, and mask bit combinations is external to this JSON; this chunk supplies perf metadata, not the silicon specification.
