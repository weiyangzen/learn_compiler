# Chunk Research: chunk_e893fc770db7_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: 6628-11745

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore interconnect PMU event JSON table used by Linux `perf`. It is declarative data, not executable code. The visible range contains PMU event descriptors for two uncore units:

- `M2M`: Common Mesh Stop / memory-to-mesh related egress, vertical ring, WPQ, and write-tracker events.
- `M3UPI`: UPI-facing mesh/interconnect events, including credit, ring, arbitration, flit generation, ingress insert, and ingress occupancy events.

The requested line range starts inside an `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` JSON object and ends inside an `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` JSON object. Within the strict range, there are 470 complete JSON event objects plus the visible portions of those two boundary objects. Counting full objects that overlap the range gives 472 event descriptors.

## APIs And Data Surface

The exported surface is the perf PMU event schema consumed by the `pmu-events` tooling and exposed to users through generated perf event tables. Each event object describes one named metric selector with fields such as:

- `EventName`: public perf event name, e.g. `UNC_M2M_TxR_HORZ_OCCUPANCY.AD_ALL` or `UNC_M3UPI_RxC_INSERTS_VN0.BL_WB`.
- `EventCode`: hardware event selector value.
- `UMask`: unit mask selecting a sub-event, traffic class, channel, target, direction, ring, virtual network, or message type.
- `Counter`: programmable counter indexes that can count the event.
- `Unit`: uncore PMU unit name, here `M2M` or `M3UPI`.
- `BriefDescription` and `PublicDescription`: user-facing descriptions used by perf list/help output.
- `PerPkg`: package-scoped event marker.
- `Experimental`: marks these events as experimental.

The `M2M` event families visible in this chunk cover:

- Horizontal CMS egress NACK, occupancy, and injection starvation events: `UNC_M2M_TxR_HORZ_NACK`, `UNC_M2M_TxR_HORZ_OCCUPANCY`, `UNC_M2M_TxR_HORZ_STARVED`.
- Vertical CMS anti-deadlock slot, bypass, full/not-empty cycles, inserts, NACK, occupancy, and starvation events, split across regular ring classes and `AKC`/`TGC` extension selectors: `UNC_M2M_TxR_VERT_*`.
- Vertical ring in-use events by ring and direction: `UNC_M2M_VERT_RING_AD_IN_USE`, `AK_IN_USE`, `AKC_IN_USE`, `BL_IN_USE`, `IV_IN_USE`, and `TGC_IN_USE`.
- Write pending queue and write tracker events: `UNC_M2M_WPQ_FLUSH`, `WPQ_NO_REG_CRD`, `WPQ_NO_REG_CRD_PMM`, `WPQ_NO_SPEC_CRD`, `WR_TRACKER_FULL`, `WR_TRACKER_INSERTS`, `WR_TRACKER_NE`, `WR_TRACKER_OCCUPANCY`, and posted/nonposted tracker inserts/occupancy.

The `M3UPI` event families visible in this chunk cover:

- Agent 0/1 AD and BL credit acquired/occupancy events for target groups `TGR0` through `TGR10`.
- Clock, CMS clock, die-to-core/die-to-UPI sent, distress, egress ordering, horizontal ring in-use, CHA/M2 credit-empty, external miscellaneous, multi-slot receive, ring bounce, sink starvation, and source throttle events.
- Receive-control arbitration events for VN0/VN1: arbitration lost, no credit, no request, and miscellaneous arbitration windows/programming states.
- Receive-control credit/flit pipeline events: bypassed, credit miscellaneous, credit occupancy, not-empty cycles, data flits not sent, BL flit generation/slotting, header flit generation, header flits sent/not sent, and held-message events.
- VN0/VN1 ingress queue insert and occupancy events by AD message class (`REQ`, `RSP`, `SNP`) and BL message class (`NCB`, `NCS`, `RSP`, `WB`).

Most events use counters `0,1,2,3`; `UNC_M3UPI_RxC_BYPASSED` and `UNC_M3UPI_RxC_HELD` are visible with counters `0,1,2`.

## Control Flow

There is no runtime control flow in this chunk. The file is a JSON array of event objects. The only ordering is the table order used by the perf event-generation pipeline:

1. Completion of horizontal `M2M` CMS egress events from the previous chunk.
2. `M2M` vertical CMS egress and vertical ring usage events.
3. `M2M` WPQ/write-tracker events.
4. Transition to `M3UPI` credit, clock, ring, distress, and receive-control events.
5. Beginning of VN1 receive-control occupancy events, which continues beyond this chunk.

At build time, Linux perf tooling parses this JSON data into generated PMU event tables. At runtime, perf users select an `EventName`; perf maps the descriptor to the event code/unit mask/counter constraints for the relevant uncore PMU.

## State And Data Model

The chunk models hardware counting state indirectly. It does not allocate, mutate, or own software state. Its data describes which hardware transactions or cycles can be counted by Ice Lake Xeon uncore PMU boxes.

The visible `M2M` state domains include:

- CMS transgress-buffer behavior for packets entering horizontal or vertical mesh rings.
- Ring classes `AD`, `AK`, `AKC`, `BL`, `IV`, and `TGC`, with credited/uncredited variants where available.
- Agent-specific vertical egress traffic for agent 0 and agent 1.
- Ring direction and lane selection such as up/down, even/odd, left/right.
- Memory-side write pressure through WPQ and write tracker fullness, occupancy, inserts, and credit starvation.

The visible `M3UPI` state domains include:

- UPI agent credit acquisition and occupancy for AD/BL rings and target groups.
- Mesh and horizontal ring utilization, bounce, distress, ordering, and starvation indicators.
- Receive-control arbitration outcomes for virtual networks VN0 and VN1.
- Header/data flit generation, slotting, hold, and backpressure conditions.
- Ingress queue inserts and occupancy used with companion not-empty or allocation events to derive average occupancy or queuing latency.

All visible event objects are marked `Experimental: "1"` and `PerPkg: "1"`, so downstream users should treat the event names and descriptions as package-scope experimental PMU metadata rather than stable kernel ABI constants.

## Dependencies

This chunk depends on the surrounding JSON file for array structure and complete boundary objects. The opening `[` and closing `]` are outside this range, and the first/last visible objects are split across adjacent chunks.

External dependencies are data-consumer dependencies rather than code calls:

- Linux `tools/perf/pmu-events` JSON schema and generation scripts.
- perf uncore PMU support that understands `Unit`, `EventCode`, `UMask`, counter masks, package scope, and experimental flags.
- Ice Lake Xeon uncore hardware definitions for `M2M` and `M3UPI` units.
- The rest of the same `uncore-interconnect.json` file for adjacent event families and for complete VN1 occupancy coverage.

There are no local includes, functions, classes, imports, macros, or direct symbol references in this chunk.

## Risks And Review Notes

- Boundary incompleteness matters. The line range starts after the `BriefDescription`, `Counter`, and `EventCode` fields of `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD`, and ends before the `UMask` and `Unit` fields of `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP`.
- Event selector data is hardware-sensitive. A wrong `EventCode` or `UMask` would make perf program the wrong uncore event, producing misleading performance data rather than an obvious build failure.
- Repeated families are mechanically patterned across agents, target groups, virtual networks, rings, channels, and traffic classes. This makes drift easy to miss: a single swapped suffix, mask, or description can look plausible.
- Some descriptions contain copy/paste inconsistencies visible in this range, such as VN0 occupancy text referring to "UPI VN1 Ingress" semantics. These may be inherited from vendor event data, but they are user-visible through perf descriptions.
- All events in this chunk are experimental. Consumers should avoid assuming long-term naming or semantic stability without checking the source event tables for their target kernel version.
- Counter constraints differ for a few `M3UPI_RxC_*` families. Code or documentation that assumes every event here is countable on counters `0,1,2,3` will be wrong for families constrained to `0,1,2`.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` and earlier horizontal NACK variants, including fields not visible in this range.
- Next chunk: completes `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` and continues the VN1 occupancy variants such as `AD_SNP`, `BL_NCB`, `BL_NCS`, `BL_RSP`, and `BL_WB`.
- Earlier and later chunks of the same file are needed to understand the full uncore interconnect event catalog and whether related not-empty/allocation companion events exist for every occupancy family.
- Build-time generation behavior is outside this chunk; the exact parser, generated C tables, and runtime perf lookup paths must be inspected under `tools/perf/pmu-events` and related perf code.
