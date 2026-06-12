# Chunk Research: chunk_6581794e160c_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json`
Line range: 3921-4392

## Scope

This chunk is the final slice of the Haswell-EX/Haswell-X uncore interconnect PMU event JSON file. It is declarative event metadata consumed by Linux `perf` tooling, not executable C code. The range starts in the middle of the `UNC_S_RxR_CRD_STARVED.IV` SBOX event object and ends with the closing `]` of the JSON array.

The complete objects visible after the partial opener cover SBOX ring ingress/egress allocation, occupancy, ADS-used, and starvation events, then transition into UBOX clock, event-message, filter-match, PHOLD, RACU, and U2C monitor events. All visible events are package-scoped through `"PerPkg": "1"` and describe uncore counters rather than per-core architectural counters.

## APIs And Event Surface

The public surface is the PMU event table entries exported to the perf event database. Each object defines an event alias with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, optional `PublicDescription`, and `PerPkg`.

Visible SBOX event families:

- `UNC_S_RxR_CRD_STARVED.IV`: tail of an ingress credit-starvation event, with event code `0x14`, unit mask `0x20`, counters `0,1,2,3`, and unit `SBOX`.
- `UNC_S_RxR_INSERTS.*`: ingress allocation events for AD bounces, AD credits, AK, BL bounces, BL credits, and IV. These all use event code `0x13`, counters `0,1,2,3`, unit `SBOX`, and per-ring/unit masks `0x2`, `0x1`, `0x10`, `0x8`, `0x4`, and `0x20`.
- `UNC_S_RxR_OCCUPANCY.*`: ingress buffer occupancy events for the same AD/AK/BL/IV categories. These use event code `0x11` and the same masks as `RxR_INSERTS`.
- `UNC_S_TxR_ADS_USED.AD`, `.AK`, and `.BL`: egress ADS-used events using event code `0x4`, unit masks `0x1`, `0x2`, and `0x4`. These have only brief descriptions and no public description text.
- `UNC_S_TxR_INSERTS.*`: egress allocation events for AD bounces, AD credits, AK, BL bounces, BL credits, and IV. These use event code `0x2`.
- `UNC_S_TxR_OCCUPANCY.*`: egress buffer occupancy events for the same AD/AK/BL/IV categories. These use event code `0x1`.
- `UNC_S_TxR_STARVED.AD`, `.AK`, `.BL`, and `.IV`: egress injection-starvation events onto the AD, AK, BL, and IV rings. These use event code `0x3` and unit masks `0x1`, `0x2`, `0x4`, and `0x8`.

Visible UBOX event families:

- `UNC_U_CLOCKTICKS`: UBOX clock ticks on counters `0,1`; this entry has no explicit `EventCode` or `UMask` in the chunk.
- `UNC_U_EVENT_MSG.DOORBELL_RCVD`: virtual logical wire or doorbell message received, using event code `0x42`, unit mask `0x8`, counters `0,1`.
- `UNC_U_FILTER_MATCH.DISABLE`, `.ENABLE`, `.U2C_DISABLE`, and `.U2C_ENABLE`: filter match events, all using event code `0x41` with masks `0x2`, `0x1`, `0x8`, and `0x4`.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`: PHOLD assert-to-ack cycles, using event code `0x45`, mask `0x1`.
- `UNC_U_RACU_REQUESTS`: outstanding RACU/register request tracking, using event code `0x46` and no visible `UMask`.
- `UNC_U_U2C_EVENTS.*`: events sent from uncore to core thread 0/1 or all cores, including `CMC`, `LIVELOCK`, `LTERROR`, `MONITOR_T0`, `MONITOR_T1`, `OTHER`, `TRAP`, and `UMC`. These use event code `0x43` with masks `0x10`, `0x4`, `0x8`, `0x1`, `0x2`, `0x80`, `0x40`, and `0x20`.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is data driven:

1. The perf PMU event build tooling reads this JSON array as architecture-specific event metadata.
2. Each event object becomes a named perf event alias for Haswell-X uncore PMUs.
3. At runtime, user-facing event names such as `UNC_S_TxR_OCCUPANCY.AD_CRD` are resolved to unit-specific PMU configuration fields.
4. Perf programs the relevant uncore PMU unit, counter set, event code, and unit mask described by the selected object.

The file order groups related hardware event families. The SBOX section proceeds from ingress credit starvation into ingress allocation/occupancy, egress ADS usage, egress allocation/occupancy, and egress starvation. The chunk then switches to UBOX package-management and uncore-to-core event delivery counters before the JSON array closes.

## State And Data Effects

- This chunk defines no mutable program state; it encodes hardware PMU event metadata.
- `Unit` selects the uncore PMU block. Most of the chunk targets `SBOX`; the final section targets `UBOX`.
- `Counter` constrains which physical counters can count each event. SBOX events in this range use counters `0,1,2,3`, while UBOX events use counters `0,1`.
- `EventCode` and `UMask` are the key hardware programming values. Events in the same family share an event code and differ primarily by unit mask.
- `PerPkg: "1"` marks these events as package-level uncore events rather than per-logical-CPU events.
- `BriefDescription` provides the alias label shown in event listings; `PublicDescription`, where present, provides longer help text for users and documentation generation.
- The repeated AD/AK/BL/IV and bounce/credit naming scheme is semantically meaningful. It distinguishes ring types and traffic classes rather than duplicate data.

## Dependencies

- The chunk depends on the surrounding JSON array syntax from earlier lines. Because line 3921 starts inside an object, the object key order and opening `{` for `UNC_S_RxR_CRD_STARVED.IV` are outside this range.
- Linux perf PMU event tooling expects this schema and string-encoded values for fields such as `EventCode`, `UMask`, `Counter`, `Unit`, and `PerPkg`.
- Runtime interpretation depends on the Haswell-X uncore PMU driver and perf's generated event tables mapping `SBOX` and `UBOX` unit names to discoverable PMUs.
- Hardware semantics come from Intel uncore performance monitoring documentation. The JSON describes names, codes, masks, counters, and prose, but not complete programming rules, counter overflow behavior, privilege constraints, or errata.
- The rest of `uncore-interconnect.json` defines earlier QPI/R2PCI/R3QPI/IIO/SBOX event families and the earlier members of `UNC_S_RxR_CRD_STARVED.*`.

## Risks And Invariants

- Manual edits are risky because event names, event codes, masks, and unit names are a hardware ABI for perf users. A syntactically valid JSON change can silently program the wrong uncore counter.
- The chunk starts mid-object. Any chunk-level validation must include preceding lines to parse the full JSON array.
- Some entries intentionally omit fields that most neighboring entries have. `UNC_U_CLOCKTICKS` has no visible `EventCode` or `UMask`, `UNC_U_RACU_REQUESTS` has no `UMask`, and `UNC_S_TxR_ADS_USED.*` lacks `PublicDescription`; consumers must tolerate schema variability already present in perf event files.
- `PublicDescription` text contains visible wording issues, such as "the Ingress but unable to forward", and repeated generic descriptions across masks. These are documentation quality issues, not necessarily programming errors.
- Ring masks are not monotonically ordered by description: AD credits use `0x1`, AD bounces `0x2`, BL credits `0x4`, BL bounces `0x8`, AK `0x10`, and IV `0x20` for several SBOX families. Normalization scripts must preserve these exact values.
- Event family naming differs between ingress and egress starvation: ingress credit starvation uses `RxR_CRD_STARVED` and bounce/credit qualifiers, while egress starvation uses `TxR_STARVED` and ring names only.
- `UNC_S_RxR_CRD_STARVED.IFV` appears immediately before this chunk in the surrounding context, while the visible tail is `UNC_S_RxR_CRD_STARVED.IV`. Cross-checking spelling is needed before any cleanup because `IFV` may be intentional hardware nomenclature or a typo.

## Unresolved Cross-Chunk References

- The opening fields of `UNC_S_RxR_CRD_STARVED.IV` are before line 3921, so this report cannot independently confirm its `BriefDescription` from the requested range alone.
- Earlier chunks are needed to describe the full SBOX `RxR_CRD_STARVED` family, including AD, BL, AK, and `IFV` variants.
- The file-level opening array and any earlier event ordering conventions are outside this chunk.
- Perf's JSON parser, generated pmu-events tables, and Haswell-X uncore PMU runtime driver are outside this data file and must be examined to determine exact acceptance rules for missing `EventCode`, missing `UMask`, and package-level unit matching.
- Intel documentation or neighboring architecture JSON files are needed to verify whether the visible event codes, unit masks, descriptions, and `IFV`/`IV` spellings match the intended Haswell-X hardware definitions.
