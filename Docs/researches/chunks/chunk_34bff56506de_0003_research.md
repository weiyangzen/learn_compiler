# Chunk Research: chunk_34bff56506de_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 10338-11977

## Scope

This chunk covers the tail of the Ice Lake Xeon uncore cache PMU event JSON file. It begins inside an existing JSON object for `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` and continues through the final `]` closing the top-level event array. All visible records describe CHA-unit uncore events exposed to Linux perf's pmu-events table generator and runtime event lookup.

The chunk is declarative data, not executable code. Each JSON object is an event descriptor with fields such as `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`. The dominant themes are CMS horizontal egress counters, CMS vertical egress counters, vertical ring utilization counters, writeback push outcomes, memory-controller write-credit stalls, and XPT prefetch traffic/drop counters.

## APIs And Event Surfaces

The externally consumed API surface is the list of `EventName` strings and their associated perf encodings. Every visible complete record has `Unit: "CHA"`, `Counter: "0,1,2,3"`, `Experimental: "1"`, and `PerPkg: "1"` unless noted below. These entries become named perf events for the Ice Lake Xeon CHA PMU.

### Horizontal CMS Transgress/Egress Events

- Lines 10338-10342 complete `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL`, using event code `0xA3` and umask `0x44`. The object begins before the chunk, so its `BriefDescription`, `Counter`, `EventCode`, and `EventName` are cross-chunk context.
- Lines 10345-10374 finish the `UNC_CHA_TxR_HORZ_CYCLES_NE` variants visible in this chunk: `BL_CRD` (`0x40`), `BL_UNCRD` (`0x4`), and `IV` (`0x8`). These count cycles where horizontal transgress buffers are not empty.
- Lines 10378-10473 define `UNC_CHA_TxR_HORZ_INSERTS` variants with event code `0xA1`: `AD_ALL` (`0x11`), `AD_CRD` (`0x10`), `AD_UNCRD` (`0x1`), `AK` (`0x2`), `AKC_UNCRD` (`0x80`), `BL_ALL` (`0x44`), `BL_CRD` (`0x40`), `BL_UNCRD` (`0x4`), and `IV` (`0x8`). These count allocations into horizontal transgress buffers.
- Lines 10477-10572 define `UNC_CHA_TxR_HORZ_NACK` variants with event code `0xA4`: the same AD, AK, AKC, BL, and IV breakdown used by inserts. These count egress packets NACKed onto the horizontal ring.
- Lines 10576-10671 define `UNC_CHA_TxR_HORZ_OCCUPANCY` variants with event code `0xA0`: the same visible AD, AK, AKC, BL, and IV breakdown. These expose occupancy events for horizontal transgress buffers.
- Lines 10675-10748 define `UNC_CHA_TxR_HORZ_STARVED` variants with event code `0xA5`: `AD_ALL`, `AD_UNCRD`, `AK`, `AKC_UNCRD`, `BL_ALL`, `BL_UNCRD`, and `IV`. These count injection starvation when a CMS transgress buffer cannot send to the horizontal ring for a long period.

### Vertical CMS Egress Events

- Lines 10752-10792 define `UNC_CHA_TxR_VERT_ADS_USED` with event code `0x9C` for vertical anti-deadlock-slot usage: `AD_AG0`, `AD_AG1`, `BL_AG0`, and `BL_AG1`.
- Lines 10796-10891 define vertical bypass events split across `UNC_CHA_TxR_VERT_BYPASS` (`0x9D`) for AD, AK, BL, and IV variants and `UNC_CHA_TxR_VERT_BYPASS_1` (`0x9E`) for `AKC_AG0` and `AKC_AG1`.
- Lines 10895-10990 define `UNC_CHA_TxR_VERT_CYCLES_FULL0` (`0x94`) for AD, AK, BL, and IV agent variants plus `UNC_CHA_TxR_VERT_CYCLES_FULL1` (`0x95`) for AKC agent variants. The public descriptions say these count cycles where the vertical egress was "Not Full", despite the event names and brief descriptions saying `FULL`.
- Lines 10994-11089 define `UNC_CHA_TxR_VERT_CYCLES_NE0` (`0x96`) and `UNC_CHA_TxR_VERT_CYCLES_NE1` (`0x97`) for cycles where vertical egress is not empty.
- Lines 11093-11188 define `UNC_CHA_TxR_VERT_INSERTS0` (`0x92`) and `UNC_CHA_TxR_VERT_INSERTS1` (`0x93`) for vertical egress allocations.
- Lines 11192-11287 define `UNC_CHA_TxR_VERT_NACK0` (`0x98`) and `UNC_CHA_TxR_VERT_NACK1` (`0x99`) for vertical egress NACKs.
- Lines 11291-11386 define `UNC_CHA_TxR_VERT_OCCUPANCY0` (`0x90`) and `UNC_CHA_TxR_VERT_OCCUPANCY1` (`0x91`) for vertical egress occupancy.
- Lines 11390-11496 define `UNC_CHA_TxR_VERT_STARVED0` (`0x9A`) and `UNC_CHA_TxR_VERT_STARVED1` (`0x9B`) for vertical egress injection starvation. The final `UNC_CHA_TxR_VERT_STARVED1.TGC` entry uses umask `0x4` but has a brief/public description copied from "AKC - Agent 0".

### Vertical Ring In-Use Events

- Lines 11500-11540 define `UNC_CHA_VERT_RING_AD_IN_USE` with event code `0xB0` and direction/parity variants `DN_EVEN` (`0x4`), `DN_ODD` (`0x8`), `UP_EVEN` (`0x1`), and `UP_ODD` (`0x2`).
- Lines 11544-11584 define `UNC_CHA_VERT_RING_AKC_IN_USE` with event code `0xB4` and the same four direction/parity masks.
- Lines 11588-11628 define `UNC_CHA_VERT_RING_AK_IN_USE` with event code `0xB1` and the same four direction/parity masks.
- Lines 11632-11672 define `UNC_CHA_VERT_RING_BL_IN_USE` with event code `0xB2` and the same four direction/parity masks.
- Lines 11676-11694 define `UNC_CHA_VERT_RING_IV_IN_USE` with event code `0xB3`, only `DN` (`0x4`) and `UP` (`0x1`) variants. Its description says there is only one IV ring and advises combining up/down selections to observe even or odd rings, but no `UP_EVEN`, `DN_EVEN`, `UP_ODD`, or `DN_ODD` event names are present in this chunk.
- Lines 11698-11738 define `UNC_CHA_VERT_RING_TGC_IN_USE` with event code `0xB5` and the same four direction/parity masks used by AD, AKC, AK, and BL.

### Writeback, iMC Credit, And XPT Prefetch Events

- Lines 11742-11760 define `UNC_CHA_WB_PUSH_MTOI.LLC` and `.MEM` with event code `0x56`, distinguishing WbPushMtoI pushes to LLC (`0x1`) from pushes to memory (`0x2`).
- Lines 11764-11909 define `UNC_CHA_WRITE_NO_CREDITS.MC0` through `.MC13` with event code `0x5A`. `MC0`-`MC7` have explicit umasks `0x1` through `0x80`; `MC8`-`MC13` have no visible `UMask` field in this chunk.
- Lines 11912-11974 define `UNC_CHA_XPT_PREF` with event code `0x6f`: `DROP0_CONFLICT` (`0x8`), `DROP0_NOCRD` (`0x4`), `DROP1_CONFLICT` (`0x80`), `DROP1_NOCRD` (`0x40`), `SENT0` (`0x1`), and `SENT1` (`0x10`).

## Control Flow

There is no runtime control flow in this chunk. Control is data-driven:

- Linux perf's pmu-events build tooling parses the top-level JSON array and converts each object into generated event-table data.
- At runtime, perf event lookup matches user-facing `EventName` strings to generated descriptors and programs the CHA PMU using `EventCode`, optional `UMask`, supported counters, package scope, and unit metadata.
- The file ordering groups events by hardware block and event-code family. Consumers should not depend on order for semantics, but merge tooling should preserve order to keep generated tables stable and reviews tractable.
- The range ends at line 11977 with the closing JSON array, so this chunk is the final chunk for this source file.

## State And Data Effects

The chunk defines static PMU metadata. It does not mutate state directly, but it affects generated perf data tables and therefore the encodings users can request by name.

Important data invariants visible in this chunk:

- `Unit` is consistently `CHA`, tying every event to the CHA uncore PMU.
- `Counter` is consistently `0,1,2,3` for complete visible records, so the events are declared available on four programmable CHA counters.
- `PerPkg` is consistently `1`, marking package-level scope rather than per-core scope.
- `Experimental` is consistently `1`, which downstream tooling may expose as experimental metadata.
- `EventCode` groups align with event families: horizontal occupancy/inserts/not-empty/NACK/starved use `0xA0`-`0xA5`; vertical egress uses `0x90`-`0x9E`; vertical ring in-use uses `0xB0`-`0xB5`; WbPushMtoI uses `0x56`; write credit starvation uses `0x5A`; XPT prefetches use `0x6f`.
- Several aggregate "All" variants use bitwise combinations of credited/uncredited masks, such as AD all `0x11` and BL all `0x44`.

## Dependencies

This JSON data depends on the perf pmu-events schema accepted by tools under `sources/linux/tools/perf/pmu-events/`. The schema and generators are outside this chunk, but the visible field names are the standard PMU event descriptor fields consumed by those tools.

Hardware and naming dependencies visible in descriptions include:

- Ice Lake Xeon CHA uncore PMU register semantics for event codes and umasks.
- Common Mesh Stop transgress/egress buffers and horizontal/vertical mesh rings.
- Ring classes named AD, AK, AKC, BL, IV, and TGC.
- Agent suffixes `AG0` and `AG1`, credited/uncredited suffixes, and direction/parity suffixes `UP_EVEN`, `UP_ODD`, `DN_EVEN`, and `DN_ODD`.
- iMC write-credit accounting for memory controller filters `MC0` through `MC13`.
- XPT prefetch path counters for sent traffic and drops caused by conflicts or no credits.

## Risks And Invariants

- The chunk begins mid-object at line 10338. A standalone chunk parser would not see the object opening or the first fields for `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL`; the merged per-file report must resolve that object with the previous chunk.
- The whole file is valid JSON when parsed as a complete document, but this line range alone is not a valid independent JSON document because it starts inside an object.
- `UNC_CHA_TxR_HORZ_STARVED.AD_ALL` and `.AD_UNCRD` both use umask `0x1`; similarly `.BL_ALL` and `.BL_UNCRD` both use `0x4`. The descriptions claim "All == Credited + Uncredited", but no distinct credited horizontal-starvation variants are visible in this chunk. This may be intentional hardware behavior or copied metadata that should be checked against adjacent chunks or vendor source.
- `UNC_CHA_TxR_VERT_CYCLES_FULL0/1` event names and brief descriptions say "Queue Is Full", while the public descriptions say "was Not Full". This wording conflict can mislead users and should be verified against Intel event documentation or neighboring architecture files.
- Several `*_1.AKC_AG1` public descriptions mention "Ring transactions from Agent 0" instead of Agent 1, likely copied text: `VERT_CYCLES_FULL1.AKC_AG1`, `VERT_CYCLES_NE1.AKC_AG1`, `VERT_INSERTS1.AKC_AG1`, and `VERT_OCCUPANCY1.AKC_AG1`.
- `UNC_CHA_TxR_VERT_STARVED1.TGC` has a TGC event name but "AKC - Agent 0" text in both descriptions. That mismatch could be a documentation bug, and the umask `0x4` suggests it is distinct from AKC agent masks.
- `UNC_CHA_WRITE_NO_CREDITS.MC8` through `.MC13` omit `UMask`, unlike `MC0` through `MC7`. If perf's generator requires `UMask` for event filters, these entries may encode only the base event code or rely on implicit behavior. This should be checked against the pmu-events schema and corresponding Intel data.
- Several vertical ring descriptions contain stale platform wording such as "JKT" and phrasing gaps like "We really have two rings in --". These are documentation-quality risks rather than JSON syntax risks, but they affect user-facing help text.
- The event names use mixed capitalization in event codes (`0x6f` lowercase for XPT) while most other event codes are uppercase hex. JSON parsing is unaffected, but generated output comparisons may preserve this textual form.

## Unresolved Cross-Chunk References

- The beginning of `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` is in the previous chunk. Its complete object should be merged before summarizing the full file.
- Earlier horizontal `CYCLES_NE` variants such as AD, AK, and AKC likely appear before line 10338 and are needed for a full family inventory.
- The top of the file, metadata comments if any, and all earlier event families are outside this range.
- The pmu-events schema, generated C tables, and perf runtime lookup code are outside this chunk; this report infers their role from field names and path conventions.
- Hardware truth for questionable descriptions and missing `UMask` fields requires comparison with Intel uncore event references or related architecture JSON files outside this chunk.
