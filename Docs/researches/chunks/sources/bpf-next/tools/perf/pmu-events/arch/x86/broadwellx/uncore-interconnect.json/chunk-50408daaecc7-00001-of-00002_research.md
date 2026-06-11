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
