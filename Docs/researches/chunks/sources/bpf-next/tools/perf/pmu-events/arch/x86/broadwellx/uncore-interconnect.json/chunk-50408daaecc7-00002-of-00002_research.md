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
