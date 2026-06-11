# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json/chunk-59352f34a9e1-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json/chunk-59352f34a9e1-00002-of-00003_research.md` |
| 3 | 524288-606395 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json/chunk-59352f34a9e1-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-59352f34a9e1-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`

This chunk is a JSON PMU event catalog for Cascade Lake X uncore interconnect monitoring. It defines perf-visible event records as objects with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, `PerPkg`, `Experimental`, and sometimes `Deprecated`.

Important visible units are `IRP`, `M2M`, and `M3UPI`. `IRP` entries use counters `0,1` and cover inbound/outbound request handling, coherent ops, snoop responses, P2P traffic, FAF queues, cache/request occupancy, and PCIe-facing credit stalls. `M2M` entries use counters `0,1,2,3` and cover Mesh-to-Memory behavior: CMS credits, direct-to-core/UPI bypass decisions, directory lookups/updates, iMC reads/writes, PMM/DRAM queue credits, prefetch CAM, ring usage/bounces/starvation, ingress/egress queues, tracker occupancy, and credit stalls. `M3UPI` begins near the end of the chunk and mirrors many CMS/ring credit concepts with counters mostly `0,1,2`, with some narrower counter availability such as `UNC_M3UPI_AG1_BL_CRD_OCCUPANCY.*` using only counter `0`.

The key integration role is declarative: each object maps a human-readable perf event name like `UNC_M2M_IMC_READS.ALL` to low-level programming fields such as `EventCode: "0x37"` and `UMask: "0x4"`. Families are encoded by shared `EventCode` plus suffix-specific `UMask`, for example `UNC_I_SNOOP_RESP.*`, `UNC_M2M_DIRECTORY_UPDATE.*`, and many `*_TGR0` through `*_TGR5` transgress variants. Aggregate events are also represented as normal records with combined masks, such as `ALL` masks.

Dependencies are implicit in the file format and path: consumers must understand the perf PMU event JSON schema and preserve exact string values. Boolean-like fields are encoded as strings, e.g. `"Experimental": "1"`, `"PerPkg": "1"`, and `"Deprecated": "1"`, so schema consumers should not assume native JSON booleans.

Risks and data-quality notes visible in the chunk: many events are marked `Experimental`; some are explicitly `Deprecated` but still present with replacement guidance in descriptions; naming is not fully uniform (`CRD` vs `CREDITS`, `CH0` vs `CHN0`); descriptions contain typos or inconsistencies such as `PCIDCAHin5t`, “prefect queue”, and `CYCLES_FULL` public text saying “Not Full” for some vertical egress events. The provided chunk ends mid-object at `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5`, so the full JSON validity and remaining records cannot be assessed from this view alone.

Study notes: read each event as `(Unit, EventCode, UMask, Counter)` rather than by name alone. Occupancy events accumulate queue depth over cycles and often pair with insert/allocation events for average latency or residency calculations. Credit, no-credit, full, not-empty, bounce, NACK, bypass, and starvation families are especially useful for diagnosing mesh/interconnect pressure, but experimental/deprecated markers should be checked before treating results as stable ABI-like interfaces.

### Chunk 2: `chunk-59352f34a9e1-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`

This chunk is a partial view of a perf PMU events JSON table for Cascade Lake X uncore interconnect events, specifically many `M3UPI` unit events. It defines event metadata consumed by perf’s PMU event tooling: `EventName`, `EventCode`, `UMask`, supported `Counter`, `Unit`, package scope, descriptions, and experimental status.

Important visible configuration patterns:
- Almost every event has `"Unit": "M3UPI"` and `"PerPkg": "1"`, so these are package-level uncore events.
- Most entries are `"Experimental": "1"`.
- Counters are usually `"0,1,2"`, but some occupancy/snoop fanout events are limited to `"Counter": "0"`.
- Event families share an `EventCode` and vary by `UMask`, e.g.:
  - `UNC_M3UPI_RxC_ARB_*` for arbitration loss, no-credit, no-request, and misc arbitration cases.
  - `UNC_M3UPI_RxC_*` for ingress/receive-side queues, credits, flit generation, packing, collision, and VNA credit tracking.
  - `UNC_M3UPI_RxR_*` and `UNC_M3UPI_TxR_*` for mesh/common mesh stop ingress/egress occupancy, inserts, bypass, starvation, NACK, ADS, and ring use.
  - `UNC_M3UPI_TxC_*` for transmit-side flow queues, speculative arbitration, arbitration failure, and snoop fanout.
  - `UNC_M3UPI_*_RING_*_IN_USE` for vertical ring AD/AK/BL/IV utilization by direction and even/odd ring selection.
  - `UNC_M3UPI_UPI_PEER_*_CREDITS_EMPTY` for peer UPI AD/BL credit exhaustion.

Dependencies are data-level rather than code imports. The schema depends on perf’s pmu-events parser accepting string hex fields (`EventCode`, `UMask`), counter lists, optional `PublicDescription`, and flags like `Experimental`/`PerPkg`. Event semantics depend on Intel uncore PMU hardware naming and encodings.

Integration role: this file contributes named events for `perf list` and `perf stat -e <event>` on supported Cascade Lake X systems. The event names are the user-facing ABI-like interface; changes can affect scripts and documentation that refer to these names.

Risks and data quality notes:
- The chunk begins and ends mid-file, so JSON validity cannot be assessed from this slice alone.
- Some visible descriptions appear inconsistent with names, likely copy/paste metadata issues. Examples include BL event names whose `BriefDescription` says different message classes, and vertical “cycles full” descriptions saying “Not Full.”
- Several events lack `PublicDescription`; perf may still expose them, but documentation quality is lower.
- `Counter: "0"` restrictions are important; relaxing or ignoring them would produce invalid scheduling on hardware.
- Long repeated descriptions make event families easy to generate incorrectly; review should compare `EventName`, `BriefDescription`, `UMask`, and `PublicDescription` together.

Study notes:
- Treat each `EventCode` plus `UMask` as the actual hardware selector; `EventName` is the stable alias.
- Queue metrics commonly come in triples: inserts, cycles not empty, and occupancy, intended for average occupancy or latency calculations.
- Credit-related events distinguish VNA, VN0/VN1, TxQ, BGF, D2K, and peer AD/BL credits; these are central for UPI bottleneck analysis.
- Ring events separate AD, AK, BL, and IV traffic and often distinguish vertical/horizontal direction, agent, bounce/credit class, or even/odd ring.

### Chunk 3: `chunk-59352f34a9e1-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`

Partial view of a perf PMU events JSON file for Cascade Lake X uncore interconnect monitoring. This chunk contains the tail of a JSON array of event objects, mostly for `M3UPI`, `UPI`, and `UBOX` units.

Purpose: defines hardware performance event metadata consumed by perf’s PMU event tooling. Each object maps a named event to register programming fields such as `EventCode`, `UMask`, valid `Counter`s, `Unit`, and package scope via `PerPkg`.

Important configuration and symbols:
- `EventName` is the user-facing perf event identifier, e.g. `UNC_UPI_TxL_FLITS.ALL_DATA`, `UNC_UPI_RxL_BASIC_HDR_MATCH.REQ`, `UNC_U_CLOCKTICKS`.
- `EventCode` and `UMask` encode the hardware event selector and mask values.
- `Counter` constrains usable counters, commonly `0,1,2,3` for `UPI`, `0,1,2` for `M3UPI`, `0,1` for `UBOX`, and `FIXED` for `UNC_U_CLOCKTICKS`.
- `Unit` groups events by PMU block: `M3UPI`, `UPI`, `UBOX`, plus one deprecated `M2M` event.
- `Experimental`, `Deprecated`, and `PerPkg` are string-valued flags.
- `BriefDescription` and `PublicDescription` provide perf documentation text.

Visible event families:
- `UNC_M3UPI_VN{0,1}_CREDITS_USED.*` and `UNC_M3UPI_VN{0,1}_NO_CREDITS.*` track virtual-network credit use and stalls by message class.
- `UNC_UPI_*` covers UPI clocks, link power states, Tx/Rx FLIT counts, header matching, bypass, queue inserts/occupancy, credit consumption, and credit-return behavior.
- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` and `UNC_UPI_TxL_BASIC_HDR_MATCH.*` define receive/transmit protocol header class/opcode filters.
- Deprecated aliases point to newer names, especially old `*_HDR_MATCH.*`, `*_FLITS.NULL`, and `*_FLITS.PROT_HDR`.
- `UNC_U_*` events cover UBOX fixed clockticks, received interrupt/message classes, lock cycles, PHOLD cycles, DRNG activity, and RACU requests.

Dependencies and integration role: this is declarative data, not executable code. Its schema depends on perf’s PMU event JSON parser understanding fields like `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `Deprecated`, and `PublicDescription`. The file likely integrates into generated perf event tables for the `cascadelakex` x86 architecture path.

Risks:
- The chunk starts mid-token (`xample`), so validity of the full JSON cannot be confirmed from this partial view alone.
- Several descriptions appear inconsistent with event suffixes, e.g. `VN0_NO_CREDITS.NCB` has brief text saying `WB on BL`, while `VN0_NO_CREDITS.NCS` says `NCB on BL`; consumers rely more on names/masks than prose, but documentation users may be misled.
- Deprecated entries remain present and may create duplicate hardware encodings with newer event names.
- Many `Experimental` events lack detailed `PublicDescription`, making correct use dependent on external hardware documentation.
- String flags such as `"1"` require parser conventions; changing them to booleans would be schema-impacting.

Study notes: read these entries as hardware encoding tables. Group by `Unit`, then by shared `EventCode`, with each `UMask` selecting a sub-event. For FLIT events, slot masks and type masks are composable concepts described in the public text. For power events, distinguish Rx and Tx link states. For header-match events, `_OPC` variants encode opcode filters in higher `UMask` bits.
