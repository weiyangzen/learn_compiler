# Chunk Research: chunk_8f3291e49f42_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`
Line range: 6249-7419

## Scope and Structure

This chunk is the tail portion of a Linux `perf` PMU event JSON file for the Snow Ridge X uncore interconnect events. The file is declarative data consumed by the perf `pmu-events`/`jevents` generation path, not executable code. It contains JSON objects describing symbolic event aliases, raw event codes, unit masks, counter constraints, package scoping, and user-facing descriptions.

The requested line range begins inside an event object started in the previous chunk. Lines 6249-6251 only provide the tail fields for `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`: `UMask` `0x4`, `Unit` `M2M`, and the object close. From line 6252 through line 7418, this chunk contains 111 complete event objects. Line 7419 closes the top-level JSON array, making this chunk the end of the source file.

## APIs and Data Contract

The visible schema follows the perf PMU event JSON contract:

- `EventName` is the symbolic perf alias, for example `UNC_M2M_TxR_VERT_NACK0.AD_AG0` or `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode` is the raw PMU event select value, encoded as a hex string.
- `UMask` is present for most events and selects a subevent within the event code. Some events, such as `UNC_U_CLOCKTICKS`, `UNC_U_LOCK_CYCLES`, and `UNC_U_RACU_REQUESTS`, do not carry `UMask` in this chunk.
- `Counter` constrains usable counters. M2M events generally use `0,1,2,3`; UBOX programmable events use `0,1`; `UNC_U_CLOCKTICKS` uses the `FIXED` counter.
- `Unit` binds the event to the PMU unit. This chunk has 86 visible `M2M` unit entries and 26 visible `UBOX` unit entries, including the partial M2M object tail at the start.
- `PerPkg` is consistently `1`, indicating package-level uncore event scope.
- `Experimental` is present on most programmable events, but not on the fixed UBOX clockticks event.
- `BriefDescription` is always present for complete objects. `PublicDescription` is present for many descriptive M2M vertical ring/egress events and selected UBOX message/control events, but is omitted for many compact WPQ/write-tracker/M2U/RACU DRNG entries.

Consumers are expected to parse this data as part of the complete JSON array and generate perf alias tables. The public API exposed to users is the event alias string accepted by perf, backed by generated mappings from the JSON fields.

## Event Families in This Chunk

The M2M portion continues vertical common mesh stop and memory-to-memory interconnect events:

- `UNC_M2M_TxR_VERT_INSERTS0/1`: vertical egress allocation events for BL, IV, and AKC agents. The range starts with the tail of `BL_AG0`, then complete entries for `BL_AG1`, `IV_AG0`, `AKC_AG0`, and `AKC_AG1`.
- `UNC_M2M_TxR_VERT_NACK0/1`: vertical egress NACK counters for AD, AK, BL, IV, and AKC variants. These use event codes `0x98` and `0x99`.
- `UNC_M2M_TxR_VERT_OCCUPANCY0/1`: vertical egress occupancy counters for AD, AK, BL, IV, and AKC variants. These use event codes `0x90` and `0x91`.
- `UNC_M2M_TxR_VERT_STARVED0/1`: injection starvation counters for the same vertical egress domain. Most use ring or agent suffixes; one entry is named `UNC_M2M_TxR_VERT_STARVED1.TGC`.
- `UNC_M2M_VERT_RING_*_IN_USE`: vertical ring in-use counters for AD, AKC, AK, BL, IV, and TGC rings. AD/AKC/AK/BL/TGC split into up/down and even/odd ring variants; IV only has `DN` and `UP`.
- `UNC_M2M_WPQ_*`: write-pending queue flush and credit-cycle events for channels 0-2, covering regular and special credits.
- `UNC_M2M_WR_TRACKER_*`: write tracker fullness, insert, non-empty, occupancy, non-posted, and posted events for channel, mirror, non-target mirror, and power mirror variants.

The UBOX portion starts at line 7156 and covers:

- `UNC_U_CLOCKTICKS`, a fixed-counter UBOX clock tick event with `EventCode` `0xff`.
- `UNC_U_EVENT_MSG.*`, message receive events for doorbell, interrupt, IPI, MSI, and VLW with shared event code `0x42`.
- `UNC_U_LOCK_CYCLES`, IDI lock/split-lock cycle tracking.
- `UNC_U_M2U_MISC1/2/3.*`, M2M-to-UBOX credit, empty/full, and cycle status events.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, PHOLD timing.
- `UNC_U_RACU_DRNG.*`, DRNG requests for prefetch buffer empty, RDRAND, and RDSEED.
- `UNC_U_RACU_REQUESTS`, outstanding RACU register request tracking.

## Control Flow

There is no runtime control flow in this source chunk. The effective build-time flow is external:

1. The perf `jevents` tool discovers JSON files below `tools/perf/pmu-events/arch/x86`.
2. It parses the complete JSON array, including this chunk's event objects.
3. It turns each object into generated C PMU event table entries.
4. At perf runtime, CPU mapping selects the generated Snow Ridge X event table and exposes these event aliases for commands such as `perf stat -e <EventName>`.

Within the data itself, ordering is meaningful for maintainability and generated output stability. Events are grouped by PMU unit and event family: M2M vertical egress events, M2M vertical ring usage, M2M WPQ/write-tracker events, then UBOX events. No object in this chunk references another object directly.

## State and Invariants

State is encoded entirely in static JSON fields. Important invariants visible in this range:

- Complete objects have stable string-valued numeric fields rather than numeric JSON values, matching the surrounding PMU event style.
- M2M programmable events use `Counter` `0,1,2,3` and `Unit` `M2M`.
- UBOX programmable events use `Counter` `0,1` and `Unit` `UBOX`; the UBOX clockticks event is the visible fixed-counter exception.
- `PerPkg` is consistently enabled.
- Repeated `EventCode` values are intentionally disambiguated by different `UMask` values and `EventName` suffixes.
- Several groups encode bitmask progression in `UMask`: for example agent/ring variants use `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, `0x20`, `0x40`, and sometimes `0x80`.
- Line 7419 closes the top-level JSON array, so any later append must add a comma before this final bracket and preserve valid JSON.

## Dependencies and Integration

This file depends on Linux perf's PMU event JSON loader/generator rather than application code in this repository. The integration points are:

- `tools/perf/pmu-events/README` describes the `jevents` tool that locates `arch/<arch>` JSON files and generates `pmu-events.c`.
- The x86 mapfile for Snow Ridge X must map matching CPUs to this directory for these aliases to be available at runtime.
- The generated perf PMU table depends on JSON validity, required field names, and uniqueness of event aliases within the selected table.
- The hardware-facing dependency is Intel Snow Ridge X uncore PMU semantics for `M2M` and `UBOX` units. The JSON does not validate whether descriptions, masks, and event codes match silicon documentation.

## Risks and Edge Cases

- The requested range starts mid-object. A chunk merge must include the previous chunk to recover the full `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` record, including its description, counter, event code, and event name.
- `UNC_M2M_TxR_VERT_STARVED1.TGC` has `BriefDescription` and `PublicDescription` text saying `AKC - Agent 0`; the event name suffix says `TGC`. This may be intentional reuse or a copy/paste description mismatch.
- `UNC_M2M_TxR_VERT_INSERTS1.AKC_AG1` and `UNC_M2M_TxR_VERT_OCCUPANCY1.AKC_AG1` descriptions mention "Agent 0 destined for the AK ring" despite `AG1` in the event name and `AKC` in the brief description. These are visible consistency risks for users relying on descriptions.
- The vertical ring public descriptions repeatedly use topology text mentioning "JKT" and CBo examples. That may be inherited wording and should be validated against Snow Ridge X if accuracy matters.
- Some complete events have no `PublicDescription`; generated aliases may still work, but perf help output will be less descriptive.
- Repeated brief descriptions such as generic "Write Tracker Occupancy" for `MIRR_NONTGR` and `MIRR_PWR` rely on the event name for specificity.
- The final JSON array close appears in this chunk. Any automated chunk merger or editor must not duplicate or drop the closing bracket.

## Unresolved Cross-Chunk References

- The first visible lines are the closing fields of an event started before line 6249. Full analysis of `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` requires the previous chunk.
- Earlier chunks likely contain the start of the M2M file and preceding event families, including the rest of `UNC_M2M_TxR_VERT_INSERTS0` and non-vertical M2M events. Whole-file summaries should reconcile naming and mask patterns across those chunks.
- External validation of event code and mask correctness requires Intel uncore PMU documentation or adjacent generated perf tables; this chunk alone only shows the declared values.
- Runtime availability depends on the Snow Ridge X mapfile entry and perf build generation, which are outside this source range.
