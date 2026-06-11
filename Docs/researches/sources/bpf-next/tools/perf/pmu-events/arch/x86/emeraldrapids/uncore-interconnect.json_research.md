# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json/chunk-0a0059a3f1c8-00001-of-00002_research.md` |
| 2 | 262144-310937 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json/chunk-0a0059a3f1c8-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0a0059a3f1c8-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`

This chunk is a large JSON event table for Linux `perf` PMU support on Intel Emerald Rapids uncore interconnect blocks. It defines named hardware performance events that `perf` tooling can expose for package-level uncore units such as `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`.

Important fields are repeated per event object: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and descriptions. Optional configuration fields include `Experimental`, `PublicDescription`, `FCMask`, and `PortMask`. Most events are package-scoped via `"PerPkg": "1"`. Counter availability varies by unit: many `IRP` events use counters `0,1`; many `M2M`, `M3UPI`, `MDF`, and `UPI` events use `0,1,2,3`; several detailed arbitration/credit events are restricted to counter `0`.

The visible data is organized by uncore unit and event family. `IRP` entries cover cache occupancy, clockticks, FAF queues, snoop responses, inbound/outbound inserts, and Tx/Rx credit stalls. `M2M` entries cover memory-mesh clockticks, direct-to-core/direct-to-UPI behavior, directory hit/miss/update states, iMC reads/writes by channel and destination, prefetch CAM behavior, trackers, write queues, and Near Memory tag hits. `M3UPI` entries dominate the chunk and describe UPI-facing ingress/egress arbitration, credit occupancy, flit generation/slotting, FlowQ occupancy/inserts, VN0/VN1 credit fallback, packing misses, prefetch handling, and writeback pending/occupancy comparisons. `MDF` entries cover CRS egress inserts, vertical ring bounces, and distress/fast assertions. `UPI` entries begin with clockticks, direct packet attempts, link power-state counters, bypass/queue blocking, slot2 requests, and received flit classifications; the chunk ends mid-event after `"EventCode": "0x`, so the file view is incomplete.

Dependencies are schema-level rather than code-level: this file depends on the `perf` PMU event JSON format understood by the `tools/perf/pmu-events` build/conversion machinery. Event names, event codes, masks, counter lists, and unit names are ABI-relevant data because users may reference these symbolic names through `perf stat`, `perf list`, or generated event tables.

Integration role: this file maps Emerald Rapids model-specific uncore hardware events into discoverable perf events. The JSON records are likely consumed by perf’s PMU event generation pipeline to produce architecture-specific event metadata. The `Unit` value ties an event to a PMU block, while `EventCode` plus `UMask` encode the hardware selector programmed for that event.

Risks and notable data-quality issues visible in the chunk:
- The chunk is incomplete, so JSON validity cannot be established from this view.
- Many entries are marked `"Experimental": "1"`, implying unstable or less-validated counters.
- Some `BriefDescription` and `PublicDescription` text appears generic, duplicated, or inconsistent with `EventName`; for example several BL/NCB/NCS descriptions appear swapped or mislabeled.
- Hex casing is inconsistent (`0x1c` vs `0x1C`, `0x5E` vs `0x5e`), likely acceptable if parsed numerically but risky for tooling that treats strings strictly.
- Several aggregate masks combine subevents, so users must understand whether counts are mutually exclusive, summed, or logical ORs.
- Counter restrictions are significant: events limited to counter `0` can conflict with other measurements and reduce multiplexing flexibility.
- Some events have no `UMask`, relying only on `EventCode`; that is valid only if supported by the perf event schema and hardware definition.

Study notes: read this as hardware metadata, not executable logic. For each event family, compare `EventName`, `EventCode`, `UMask`, and `Counter` together; descriptions alone are not reliable enough. For latency-style calculations, the descriptions point to common pairings such as occupancy plus inserts, or cycles-not-empty plus occupancy. For ABI-sensitive changes, preserve event names unless intentionally renaming a user-visible perf symbol.

### Chunk 2: `chunk-0a0059a3f1c8-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`

This chunk is the tail of a perf PMU event JSON table for Emerald Rapids uncore interconnect monitoring. It defines event aliases consumed by Linux `perf` PMU tooling, mostly for `UPI` and `UBOX` units. Each object maps a human-readable `EventName` to hardware selector fields such as `EventCode`, optional `UMask`, usable `Counter` set, `Unit`, and package scope via `PerPkg`.

Important visible event families:

- `UNC_UPI_RxL_*`: receive-side UPI link events for header matching, flit counts, CRC errors, LLR resend requests, RxQ credit consumption, bypasses, inserts, occupancy, and slot bypass paths.
- `UNC_UPI_TxL*`: transmit-side UPI events for L0/L0p power cycles, clock-active causes, flit classes, header matching, TxQ bypass/inserts/occupancy, and VNA credit-return state.
- `UNC_U_EVENT_MSG.*`: UBOX message receive classes including VLW, MSI, IPI, doorbell, and interrupt-priority messages.
- `UNC_U_M2U_MISC*`: UBOX M2U channel/backpressure counters, mostly single-counter events with `EventCode` values `0x4d`, `0x4e`, and `0x4f`.
- `UNC_U_RACU_DRNG.*` and `UNC_U_RACU_REQUESTS`: UBOX RACU/DRNG request counters for `RDRAND`, `RDSEED`, prefetch-buffer-empty, and outstanding register requests.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`: PHOLD cycle accounting.

Most UPI events use counters `0,1,2,3`; UBOX events are more constrained, commonly `0,1` or only `0`. Many entries are marked `"Experimental": "1"`, which signals unstable or less validated event definitions to users and tooling. `PerPkg: "1"` appears throughout, indicating package-level attribution.

The key configuration pattern is repeated `EventCode` plus different `UMask` values. Examples include `UNC_UPI_RxL_FLITS.*` on `EventCode: 0x03`, `UNC_UPI_TxL_FLITS.*` on `0x02`, Tx any-flit events on `0x4A`, and UBOX message events on `0x42`. Slot masks use `0x1`, `0x2`, and `0x4`; type masks include data, LLCRD, LLCTRL, NULL, protocol header, and aggregate combinations such as `ALL_DATA`, `NON_DATA`, and `ALL_NULL`.

Integration-wise, this file supplies perf’s Emerald Rapids uncore event metadata. The generated perf event aliases depend on consistent `EventName`, `EventCode`, `UMask`, `Unit`, and counter constraints. Users can then select symbolic names instead of manually encoding raw PMU events.

Risks and study notes:

- This is a partial chunk; the first visible text begins mid-entry, so full JSON validity and earlier context are not visible here.
- Several events have sparse descriptions where `BriefDescription` is just the event name, limiting user-facing documentation quality.
- Header-match events encode complex match semantics in `UMask`; the descriptions warn that opcode matching should be disabled when message-class matching is disabled.
- Some descriptions contain typos or duplicated wording, such as `bypasssed`, `waitng`, and `ProtDDR`; these do not affect raw event programming but may surface in perf help text.
- Aggregate masks require care: slot-selection bits and packet-type bits combine, and some descriptions state slot-specific behavior, such as LLCRD only applying to slot 2.
