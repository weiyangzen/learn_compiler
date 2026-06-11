# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json/chunk-50c53a78de35-00001-of-00002_research.md` |
| 2 | 262144-310937 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json/chunk-50c53a78de35-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-50c53a78de35-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`

This chunk is a large JSON PMU event table for Intel Sapphire Rapids uncore interconnect monitoring in `tools/perf`. It defines perf-visible event aliases for uncore units including `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`, mapping human-readable `EventName`s to low-level `EventCode`, `UMask`, counter availability, and descriptions.

Important fields are consistent with Linux perf PMU event metadata: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, plus optional `Experimental`, `FCMask`, and `PortMask`. `PerPkg: "1"` indicates package-scoped uncore events. `Counter` values encode which hardware counters may program the event, commonly `0,1` for `IRP`, `0,1,2,3` for `M2M`/`UPI`, and often only `0` for detailed `M3UPI` ingress/credit events.

Major event families visible here include `UNC_I_*` IRP cache/FAF/snoop/transaction/egress events; `UNC_M2M_*` memory/interconnect events covering direct-to-core/UPI decisions, directory hit/miss/update state transitions, iMC reads/writes, prefetch CAM behavior, trackers, and write queues; `UNC_M3UPI_*` mesh-to-UPI arbitration, queueing, credits, flit generation, FlowQ, VN0/VN1/VNA credit behavior, and writeback pending/occupancy comparisons; `UNC_MDF_*` mesh data fabric CRS/SBO ingress events; and `UNC_UPI_*` link-layer, power-state, flow-control, flit, and bypass/blocking events.

Dependencies are data-driven rather than code-level: this file depends on perf’s pmu-events JSON ingestion/generation pipeline and on the kernel/perf uncore PMU naming model recognizing the listed `Unit` strings. Hardware correctness depends on Sapphire Rapids uncore event encodings matching Intel’s PMU specification. Consumers likely use `EventName` aliases through `perf stat -e`, while build tooling converts the JSON into perf event tables.

Integration-wise, this file is ABI/tooling-relevant because event names and encodings become user-facing perf aliases. Changing names, masks, or counter constraints can break scripts or silently alter measured hardware behavior. The file groups multiple raw encodings under semantic suffixes, so it acts as the bridge between architectural performance documentation and perf’s event selection UX.

Risks visible in the chunk: many entries are marked `Experimental`, so measurements may be less stable or less documented. Some descriptions appear generic, incomplete, or potentially mismatched with names, especially in `M3UPI` FlowQ/credit sections where `NCB`, `NCS`, `RSP`, and `WB` wording sometimes looks swapped. Several events omit `UMask`, implying raw event-only programming or incomplete metadata; parser/tooling must tolerate that. Hex casing varies (`0x1c` vs `0x1C`), which should parse numerically but can complicate textual comparison. The provided chunk ends mid-object at `UNC_UPI_RxL...`, so the full JSON validity and remaining events cannot be assessed from this partial view.

Study notes: treat `EventCode` plus `UMask` as the actual hardware selector and `EventName` as the perf alias. Use paired occupancy/insert/cycles-not-empty events to derive average queue occupancy or latency where descriptions suggest it. Be careful with counter constraints: detailed `M3UPI` events often require counter `0`, limiting simultaneous measurements. The event families are best studied by unit first: `IRP` for I/O request pipeline behavior, `M2M` for mesh-memory and directory/iMC paths, `M3UPI` for mesh-UPI arbitration and flit/credit pressure, `MDF` for mesh fabric routing/bounce behavior, and `UPI` for link-layer power, flit, and flow-control state.

### Chunk 2: `chunk-50c53a78de35-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`

This chunk is a JSON PMU event table fragment for Sapphire Rapids uncore interconnect monitoring in Linux `perf`. It defines event descriptors consumed by perf’s PMU event tooling, mainly for UPI link-layer traffic/power/queue behavior and UBOX message or miscellaneous uncore activity.

Important visible configuration fields:

- `EventName`: canonical perf event names such as `UNC_UPI_RxL_FLITS.DATA`, `UNC_UPI_TxL_FLITS.ALL_DATA`, `UNC_UPI_RxL_CRC_ERRORS`, and `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode`: hardware event selector, for example `0x02` for Tx flits, `0x03` for Rx flits, `0x04`/`0x05` for Tx/Rx basic header match, and `0x42` for some UBOX events.
- `UMask`: qualifier bits selecting slots, flit classes, message classes, opcode match modes, or subconditions.
- `Counter`: allowed counter indexes, commonly `0,1,2,3` for UPI and sometimes only `0` or `0,1` for UBOX.
- `Unit`: visible units are `UPI` and `UBOX`.
- `PerPkg`: set to `"1"` throughout this chunk, indicating package-scoped events.
- `Experimental`: many events are marked experimental.
- `PublicDescription`: richer user-facing descriptions for many, but not all, events.
- `FCMask` and `PortMask`: visible only on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA`, both set to zero.

The UPI events are organized around receive and transmit paths. Rx-side entries cover header matching, flit classes, CRC/LLR behavior, consumed credits, RxQ inserts, bypasses, occupancy, and slot bypass combinations. Tx-side entries cover L0/L0p power cycles, active L0p clock causes, any-flit classification, header matching, TxQ bypasses, flits, inserts, and occupancy. UBOX entries cover received messages such as VLW, MSI, IPI, interrupts, and doorbells, plus M2U miscellaneous credit/full/empty-cycle conditions, PHOLD cycles, RACU DRNG activity, and RACU request occupancy.

Dependencies are schema-level rather than code-level in this chunk: the file depends on perf’s PMU event JSON ingestion expecting these exact field names and string encodings for event selectors, masks, counters, package scope, and unit names. The event names and unit names also need to match perf’s generated event lookup and the kernel-exposed uncore PMU naming for Sapphire Rapids.

Integration role: this data enables `perf list`, event alias resolution, and user selection of named uncore events without manually entering raw event codes and masks. The descriptions also document how to combine related events, for example using Rx/Tx occupancy with inserts or not-empty cycles to estimate queue lifetime or average occupancy.

Risks and caveats visible in the chunk:

- The chunk starts mid-entry, so full-file JSON validity cannot be established from this partial view alone.
- Several entries have only `BriefDescription` and no `PublicDescription`, reducing user-facing explanation.
- Many events are `Experimental`, so semantics may be less stable or less validated.
- Some descriptions contain typos or wording issues, such as `bypasssed`, `waitng`, and `ProtDDR`.
- Header-match events encode complex behavior in `UMask`; incorrect use of message-class and opcode enable bits could produce misleading counts.
- Slot-mask semantics matter: several flit events count based on slot mask bits, and data flits may count 0-3 depending on enabled slots.
- Counter constraints vary by unit/event; tools or users must not assume every event can use every counter.

Study notes: read these entries as hardware aliases, not executable logic. The key learning value is how uncore interconnect behavior is exposed to perf: event code selects the hardware counter function, `UMask` refines the counted condition, `Unit` chooses the PMU block, and descriptions explain interpretation and valid event combinations.
