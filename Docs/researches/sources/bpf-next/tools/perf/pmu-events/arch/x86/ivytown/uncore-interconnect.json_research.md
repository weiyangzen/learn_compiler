# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-interconnect.json

Source group: `group-004501-4621dad88a2e`
Grouped report: `Docs/researches/groups/group-004501-4621dad88a2e_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/uncore-interconnect.json`

Purpose: this JSON is a declarative PMU event table for IvyTown x86 uncore interconnect monitoring. It supplies perf-visible event definitions for several uncore units, primarily `IRP`, `QPI`, `R3QPI`, and `UBOX`, with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `PerPkg`, `Unit`, and optional human-readable descriptions. Its role is data, not executable logic: consumers can map symbolic perf event names to raw programming encodings and expose help text.

Important symbols/configuration: the dominant schema keys are `EventName` as the external identifier, `EventCode` plus optional `UMask` as the hardware selector, `Counter` as allowed PMC slots, `Unit` as the PMU block, and `PerPkg: "1"` indicating package-scoped accounting. The file is heavily structured by hardware block and event family:
- `UNC_I_*` covers IRP-side inbound/outbound queueing, occupancy, transactions, tickles, and write ordering.
- `UNC_Q_*` covers QPI link-layer clocks, power states, CRCs, flit classes, Rx/Tx queue occupancy, credits, stalls, and direct2core outcomes.
- `UNC_R3_*` covers R3QPI clocks, ring utilization, ingress/egress queues, credit starvation, VN0/VN1/VNA credit use/rejects, and destination-specific credit empties.
- `UNC_U_*` covers UBOX clocks, event delivery, filter matches, lock cycles, PHOLD, and RACU-related requests.

Dependencies/integration role: this file depends on a consumer that understands the perf PMU-events JSON schema and can translate these objects into runtime event aliases/help. The repeated naming patterns imply downstream code likely groups or generates event lists by `Unit`, `EventCode`, and `UMask`. The hardware semantics in `PublicDescription` are significant for tooling and user guidance because many events are occupancy accumulators or filtered subsets that only make sense when paired with companion counters, for example occupancy plus inserts/cycles-not-empty to derive average latency or queue depth.

Risks and visible quality issues:
- Data consistency risk: several descriptions have typos or truncation (`occuapancy`, `Trackes`, `waitng`, `Thereofore`, `?` in `NCS is commonly used for ?`), which weakens generated docs.
- Alias/semantic mismatch risk: some `BriefDescription` texts appear swapped relative to `EventName`, e.g. `UNC_Q_RxL_STALLS_VN0.BGF_DRS` is described as HOM, `...BGF_HOM` as DRS, and similar swaps exist for NCB/NCS/NDR/SNP; this matters if users trust descriptions over encodings.
- Possible duplicate/overlapping definitions: `UNC_I_TRANSACTIONS.PD_PREFETCHES` and `UNC_I_TRANSACTIONS.RD_PREFETCHES` both use `EventCode 0x15` and `UMask 0x4` but differ in naming/description, suggesting aliasing or a data error.
- Sparse/incomplete records: some entries omit `BriefDescription` or `PublicDescription`, especially many `UNC_Q_MESSAGE.*` variants, so downstream help may be uneven.
- Encoding completeness risk: some events such as `UNC_I_CLOCKTICKS`, `UNC_U_CLOCKTICKS`, and some `UNC_Q_TxL_FLITS_*` entries omit `EventCode`; that may be intentional if defaults/special handling exist, but from this file alone it means consumers must tolerate non-uniform schemas.
- Counter constraints are important: many families restrict counters tightly (`0,1` or `0,1,2,3`), and some occupancy events are narrower (`Counter: "0"`), so tooling that schedules multiple events must respect per-unit slot availability.

Study notes: the file is best read as a hardware taxonomy rather than a flat list. For understanding, group events by unit first, then by metric shape:
- throughput/count events: `*_INSERTS`, `*_TRANSACTIONS`, `*_FLITS_*`, `*_CREDITS_USED`, `*_CREDITS_ACQUIRED`
- occupancy/latency proxies: `*_OCCUPANCY`, `*_CACHE_*_OCCUPANCY`, `*_CYCLES_NE`
- backpressure/starvation: `*_CREDITS_EMPTY`, `*_STALL*`, `*_NO_CREDITS*`, `*_CREDIT_CYCLES_OUT`, `*_CREDITS_REJECT`
- health/state: `*_CLOCKTICKS`, `*_POWER_CYCLES`, `*_CRC_ERRORS`, `*_LOCK_CYCLES`
A repeated pattern is that many metrics are only analytically useful in pairs: occupancy with inserts or not-empty cycles, transaction counts with occupancy for average latency, and flit class totals with data/non-data splits for bandwidth vs protocol overhead.
