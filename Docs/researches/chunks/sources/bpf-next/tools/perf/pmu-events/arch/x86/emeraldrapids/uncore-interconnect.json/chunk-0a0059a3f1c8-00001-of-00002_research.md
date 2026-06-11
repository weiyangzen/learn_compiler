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
