# Chunk Research: chunk_295783b1c2a2_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 5319-10587

## Scope

This chunk is a middle slice of the Snow Ridge X uncore I/O PMU event table. It covers only JSON event data, not executable code. The visible records all target `Unit: "M2PCIe"`, which perf's `jevents.py` maps to the generated PMU name `uncore_m2pcie`.

The requested line range intersects 489 event objects: 487 are complete inside the chunk, one starts before line 5319, and one continues after line 10587. The leading partial object is `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` from lines 5312-5322; only its tail is visible here. The trailing partial object is `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` from lines 10580-10590; its final fields are outside the requested range.

## APIs And Data Defined

- The API surface is a list of perf JSON event descriptors consumed by `tools/perf/pmu-events/jevents.py` and emitted into generated `pmu-events.c` tables.
- Every visible event has `EventName`, `EventCode`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`. Most also have `UMask`, `PublicDescription`, and `Experimental`.
- `Unit: "M2PCIe"` selects the uncore M2PCIe PMU namespace. `PerPkg: "1"` marks every visible event as package scoped.
- Most events use `Counter: "0,1,2,3"`. Twelve visible events use `Counter: "0,1"`: the five `UNC_M2P_P2P_CRD_OCCUPANCY.*` events, `UNC_M2P_TxC_CREDITS.PRQ`, and six `UNC_M2P_TxC_CYCLES_NE.*` events.
- Almost all visible records are marked `Experimental: "1"`. The two clock events, `UNC_M2P_CLOCKTICKS` and `UNC_M2P_CMS_CLOCKTICKS`, omit `Experimental`.
- The visible event-code range is broad, from `0x01` through `0xe6`, with dense repeated families around CMS agent credits, Rx/Tx ring queues, P2P credits, stalls, starvation, ring usage, and distress conditions.

Major event families in this chunk:

- Lines 5312-6169: CMS agent 0/1 AD and BL credit acquire/occupancy events, split across transgress selectors `TGR0` through `TGR10`. Most `0` event-code groups cover `TGR0`-`TGR7`; paired `1` event-code groups cover `TGR8`, `TGR9`, and `TGR10`.
- Lines 6170-6185: M2P and CMS clocktick events.
- Lines 6186-7776: receive-side cycles/inserts, IIO credits, local/remote shared and dedicated P2P credit movement, P2P occupancy, and horizontal/vertical ring bounce or sink-starvation summaries.
- Lines 7777-8732: RxR busy starvation, bypass, credit starvation, inserts, and occupancy groups, using subselectors such as `AD_ALL`, `AD_CRD`, `AD_UNCRD`, `AK`, `AKC_UNCRD`, `BL_ALL`, `BL_CRD`, `BL_UNCRD`, `IV`, and one standalone `UNC_M2P_RxR_CRD_STARVED_1`.
- Lines 8733-10425: TxC and TxR credit, cycle, insert, occupancy, bypass, NACK, ADS-used, stall, and injection-starvation events for horizontal and vertical ring traffic.
- Lines 10426-10590: vertical ring in-use events for AD, AKC, AK, and the beginning of BL ring directions/parity.

## Control Flow

There is no runtime control flow in this JSON file. The build-time control flow is data driven:

1. The perf build reads this JSON through `jevents.py`.
2. Each object is converted to a `JsonEvent`.
3. `EventCode` becomes an `event=<value>` term.
4. Nonzero `UMask` becomes `umask=<value>`.
5. `Unit: "M2PCIe"` is converted to `uncore_m2pcie`.
6. Optional fields such as `PerPkg`, descriptions, and `Experimental` are stored in generated event metadata.

At perf runtime, users address these descriptors by event name, and perf resolves them against the `uncore_m2pcie` PMU. The hardware selection is governed by the encoded event code, umask, counter mask availability, package scope, and any kernel uncore driver constraints for this PMU.

## State And Data Effects

- The chunk has no mutable program state. It declares static metadata for perf's event tables.
- The hardware state observed by these events is M2PCIe/CMS uncore state: credit acquisition and occupancy, P2P credit return/take/wait paths, IIO credit use/acquire/reject, RxC/RxR and TxC/TxR queue activity, ring occupancy, ring bypass/NACK/starvation, distress assertions, and egress ordering.
- Many event families encode logical subchannels through `UMask` bits. Single-bit masks such as `0x1`, `0x2`, `0x4`, and `0x8` select one lane/class, while aggregate masks such as `0x11` and `0x44` represent combined classes like `AD_ALL` and `BL_ALL`.
- The transgress-indexed events rely on a visible invariant: `TGR0`-`TGR7` generally use masks `0x1` through `0x80`, while `TGR8`, `TGR9`, and `TGR10` use a following event code with masks `0x1`, `0x2`, and `0x4`.
- Descriptions distinguish event meaning even when naming is mechanically regular: acquired versus occupancy credits, cycles not empty versus cycles full, inserts versus occupancy, credit starvation versus busy starvation, and sink starvation versus source throttling.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` parses this JSON, canonicalizes numeric strings, maps `Unit` to PMU names, and builds generated event strings.
- `sources/linux/tools/perf/pmu-events/Build` drives generation of `pmu-events.c` from PMU JSON files during the perf build.
- Runtime lookup and display depend on perf's generated PMU event tables, including headers under `sources/linux/tools/perf/pmu-events/` and consumers in `sources/linux/tools/perf/util/pmu.c`, `util/metricgroup.h`, and `builtin-list.c`.
- The file's model placement under `arch/x86/snowridgex/` depends on the x86 PMU mapfile machinery outside this chunk to select these events for Snow Ridge X systems.
- Hardware interpretation depends on the Linux uncore PMU driver exposing a compatible `uncore_m2pcie` PMU with counters matching these event codes and masks.

## Risks And Invariants

- JSON syntax is cross-object fragile. Because this range starts and ends inside objects, chunk-local validation must not treat the requested slice as standalone JSON.
- `EventName` strings are API names. Renaming, changing case, or changing suffixes such as `.TGR10`, `.AD_ALL`, `.BL_UNCRD`, `.DN_EVEN`, or `.UP_ODD` can break user commands, metrics, tests, or documentation references.
- `EventCode` and `UMask` pairs are the hardware contract. A typo can produce a valid generated perf event that counts the wrong hardware signal.
- Aggregated umasks are intentional. Values such as `0x11` for `AD_ALL` and `0x44` for `BL_ALL` should not be normalized to single-bit masks.
- Some records intentionally omit `UMask`, including clocktick events and `UNC_M2P_RxR_CRD_STARVED_1`. `jevents.py` will omit the `umask=` term when the field is absent.
- The repeated transgress families have non-numeric ordering in places: `TGR10` appears before `TGR8` and `TGR9` in several `*1` groups. Consumers should not infer sorted display order from numeric suffixes.
- There are visible description inconsistencies, notably `UNC_M2P_TxR_VERT_STARVED1.TGC` having a brief/public description that says `AKC - Agent 0`. This may be inherited source data, but it is a documentation risk.
- The trailing partial `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` cannot be fully audited from this chunk; its `UMask` and closing object syntax are outside the range.

## Unresolved Cross-Chunk References

- Lines before 5319 contain the beginning of `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` and earlier M2PCIe/IIO events, including the start of the CMS Agent0 AD acquired family.
- Lines after 10587 contain the end of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN`, the remaining `UNC_M2P_VERT_RING_BL_IN_USE.UP_ODD`, vertical IV ring events, and the end of the JSON array.
- The x86 `mapfile.csv` selection that binds `snowridgex` JSON to CPU model identifiers is outside this chunk.
- The generated `pmu-events.c` output is not in this source slice, so exact generated struct layout and final string escaping are inferred from `jevents.py`.
- Hardware-level definitions for M2PCIe event semantics, valid counter constraints, and any errata are not present in this JSON chunk.
