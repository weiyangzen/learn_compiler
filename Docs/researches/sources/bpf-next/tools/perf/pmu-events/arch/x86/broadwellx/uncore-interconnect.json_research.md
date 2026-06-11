# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json/chunk-50408daaecc7-00001-of-00002_research.md` |
| 2 | 262144-284126 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json/chunk-50408daaecc7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-50408daaecc7-00001-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`

This chunk is a partial JSON array of Intel Broadwell X uncore interconnect PMU event definitions for Linux `perf`. It is data/configuration, not executable code. Each object defines a named event that perf tooling can expose for Broadwell X uncore monitoring.

Important fields visible here:

- `EventName`: perf-facing symbolic event name, e.g. `UNC_I_TRANSACTIONS.READS`, `UNC_Q_RxL_FLITS_G1.DRS_DATA`, `UNC_R3_RING_AD_USED.ALL`, `UNC_S_RING_BL_USED.UP_ODD`.
- `EventCode`: hardware event select value, usually hex strings such as `0x16`, `0x35`, `0x1F`. Some clock/flit events omit `EventCode` in this chunk.
- `UMask`: unit mask filter for sub-events, when applicable.
- `Counter`: allowed counter indexes, commonly `0,1`, `0,1,2`, or `0,1,2,3`; some occupancy events are restricted to `0`.
- `Unit`: uncore PMU block, mainly `IRP`, `QPI`, `R3QPI`, and `SBOX`.
- `PerPkg`: set to `"1"` throughout the visible chunk, indicating package-scoped events.
- `BriefDescription` / `PublicDescription`: human-readable descriptions used by tooling/docs.

The visible event groups cover several interconnect domains:

- `UNC_I_*`: IRP events for inbound/outbound request traffic, cache/coherency operations, snoop responses, transaction classes, ingress/egress occupancy, and stalls.
- `UNC_Q_*`: QPI link-layer events for clock ticks, power-state cycles, flit traffic, CRC errors, link-layer retry credits, Rx/Tx queue occupancy, credit consumption, stalls, and direct-to-core spawning.
- `UNC_R3_*`: R3QPI ring-stop events for ring usage, ingress queues, QPI credits, CBox/HA/R2 credit empties, VNA/VN0/VN1 credit use/rejects, and SBo credit state.
- `UNC_S_*`: SBOX/ring events for clocks, bounce control, ring usage by AD/AK/BL/IV rings, ring bounces, starvation, and ingress bypass/starvation.

Dependencies and integration are implicit through the perf PMU events pipeline: this file must remain valid JSON and conform to the expected perf event schema consumed by `tools/perf/pmu-events`. The event names, unit names, event codes, masks, and counter constraints are hardware ABI-like data: changing them can alter what users can measure or how perf programs uncore counters.

Risks visible in the data:

- The prompt ends mid-object at `"BriefDescription": "Bypass; BL - Bounces`, so this is not a complete JSON file view.
- Several descriptions appear copy/pasted or inconsistent with names, e.g. some `UNC_Q_RxL_STALLS_*` `BriefDescription` labels do not match the message class in `EventName`, and some `UNC_R3_TxR_NACK.*` descriptions mention different ring directions/queues than the suffix suggests.
- Some descriptions contain typos or placeholders, such as `waitng`, `bypasssed`, `PCIDCAHin5t`, and `NCS is commonly used for ?`.
- Some entries omit `PublicDescription` or `EventCode`; that may be valid for this schema, but consumers must tolerate absent optional fields.
- Counter restrictions matter: occupancy accumulator events using only counter `0` are not interchangeable with general counter events.

Study notes: treat this as authoritative hardware event metadata rather than application logic. When comparing or editing, group by `Unit` and event prefix, then verify repeated `EventCode`/`UMask` families for consistency. Pay special attention to names where `BriefDescription` and `EventName` disagree, because perf users rely heavily on event names and descriptions to choose measurements.

### Chunk 2: `chunk-50408daaecc7-00002-of-00002`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`

This chunk is the tail of a perf PMU events JSON file for Broadwell-X uncore interconnect monitoring. It defines event table entries consumed by perf’s PMU event tooling, mapping human-readable event names to hardware event codes, unit masks, counters, package scope, and uncore units.

Important fields are consistent across entries: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, plus optional `BriefDescription` and `PublicDescription`. The visible units are mainly `SBOX` and `UBOX`. `SBOX` entries describe ring ingress/egress behavior such as bypasses, allocations, occupancy, and starvation. `UBOX` entries describe fixed clockticks, event-message reception, filter matches, PHOLD cycles, RACU requests, and uncore-to-core events.

Notable event families visible here include:

- `UNC_S_RxR_BYPASS.*`: SBOX ingress bypass events, split by ring/message class such as `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_RxR_CRD_STARVED.*`: ingress injection starvation due to lack of credits.
- `UNC_S_RxR_INSERTS.*` and `UNC_S_RxR_OCCUPANCY.*`: ingress allocation and occupancy counters.
- `UNC_S_TxR_INSERTS.*`, `UNC_S_TxR_OCCUPANCY.*`, and `UNC_S_TxR_STARVED.*`: egress allocation, occupancy, and ring-injection starvation.
- `UNC_S_TxR_ADS_USED.*`: address-slot usage events.
- `UNC_U_CLOCKTICKS`: UBOX fixed 48-bit clocktick counter using `Counter: "FIXED"` and `EventCode: "0xff"`.
- `UNC_U_FILTER_MATCH.*`, `UNC_U_U2C_EVENTS.*`, `UNC_U_EVENT_MSG.DOORBELL_RCVD`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, and `UNC_U_RACU_REQUESTS`: UBOX programmable counter events.

The integration role is data-driven: perf tooling can translate event names like `UNC_S_TxR_OCCUPANCY.BL_CRD` into low-level PMU selectors using `EventCode` and `UMask`. `Counter` constrains valid hardware counters, with SBOX events using `0,1,2,3`, UBOX programmable events using `0,1`, and the UBOX clocktick event using the fixed counter. `PerPkg: "1"` indicates package-scoped uncore measurement.

Dependencies are schema and tooling conventions rather than code imports. This file depends on perf’s PMU JSON parser accepting string-valued numeric fields such as `"0x14"` and comma-delimited counter lists such as `"0,1,2,3"`.

Risks and maintenance notes: this chunk starts mid-entry, so the full file structure and first visible event cannot be fully validated from the prompt alone. Event names, masks, and descriptions are repetitive and easy to mistype; small errors would silently map perf aliases to wrong hardware behavior. Some descriptions contain awkward wording, for example “Ingress but unable to forward,” suggesting these strings may be imported from vendor data and should be edited cautiously. Missing `PublicDescription` on some entries, such as `UNC_S_TxR_ADS_USED.*`, appears intentional or inherited from source data but affects user-facing perf documentation quality.

Study notes: read this as a hardware event catalog, not executable logic. The key learning path is to group entries by `Unit`, then by shared `EventCode`, and finally by `UMask` variants. Shared event codes represent a common hardware event class, while `UMask` selects the subcondition or traffic class.
