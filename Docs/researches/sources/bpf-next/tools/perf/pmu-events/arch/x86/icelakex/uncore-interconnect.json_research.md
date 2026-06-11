# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json/chunk-317c061f848a-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json/chunk-317c061f848a-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json/chunk-317c061f848a-00003-of-00004_research.md` |
| 4 | 786432-840378 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json/chunk-317c061f848a-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-317c061f848a-00001-of-00004`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`

This chunk is the start of a large JSON PMU event table for Intel Ice Lake X uncore interconnect monitoring in Linux `perf`. It defines named hardware events, mostly for `IRP` and `M2M` units, with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and sometimes `PublicDescription`.

Important event families visible here include `UNC_I_*` IRP events for cache/IRP occupancy, coherent operations, FAF/P2P queues, snoop responses, inbound transactions, and Tx/Rx credit stalls. The larger visible portion is `UNC_M2M_*`, covering CMS/M2M credit acquisition and occupancy, bypass decisions, directory hits/misses/lookups/updates, distress/throttle signals, ring utilization, iMC reads/writes by channel and memory type, prefetch CAM state, tracker state, transgress ingress/egress occupancy, scoreboard accepts/rejects, and horizontal/vertical ring behavior.

Configuration is data-driven rather than executable. `Counter` is encoded as comma-separated strings like `"0,1"` or `"0,1,2,3"`, `PerPkg` and `Experimental` are string booleans, and numeric encodings are strings in hex form. Many events share an `EventCode` and are distinguished by `UMask`, which is expected for PMU event aliases. Some event rows intentionally omit `UMask`, implying either a base event or incomplete/implicit encoding as represented in this source.

The integration role is to supply event metadata for `perf` PMU event discovery and user-facing event names. The path places it under `tools/perf/pmu-events/arch/x86/icelakex`, so downstream tooling likely parses this JSON into perf event tables for the Ice Lake X architecture. The event names are the primary ABI-like surface here: scripts, tests, dashboards, and users may refer to strings such as `UNC_M2M_IMC_READS.TO_PMM` or `UNC_I_SNOOP_RESP.ALL_HIT`.

Risks visible in this chunk are mostly data-quality and schema-consumption risks. Hex casing varies (`0x0F` vs `0x0f`, `0xE5` vs `0xe4`), so consumers must parse case-insensitively. Several rows have sparse metadata or missing `UMask` despite sibling rows having one. There are copy/paste-looking inconsistencies, such as `UNC_M2M_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` descriptions referring to transgress 4/5, and `UNC_M2M_DIRECT2UPI_TXN_OVERRIDE` having a public description about M2P clockticks. Some descriptions mention older terminology like `QPI`, `JKT`, or `CBos`, which may be inherited text rather than precise Ice Lake X wording. The provided chunk ends mid-object after `"EventCode"`, so this chunk alone is not valid standalone JSON.

Study notes: treat this as a declarative hardware-event catalog, not implementation logic. When reading it, group by `Unit`, then by event-name prefix, then by `EventCode`; the repeated `EventCode` plus different `UMask` values reveal how compound filters are exposed as individual perf aliases. Be cautious when deriving formulas from names alone: occupancy, inserts, cycles-full, credits, and stalls represent different measurement semantics even when they share a queue or channel name.

### Chunk 2: `chunk-317c061f848a-00002-of-00004`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`

This chunk is part of a perf PMU event-table JSON file for Intel Ice Lake Xeon uncore interconnect monitoring. It defines event descriptors consumed by perf’s PMU events tooling: each object maps a user-facing `EventName` to low-level counter programming fields such as `EventCode`, `UMask`, `Counter`, `Unit`, and package scoping.

Important visible configuration patterns:

- `Unit` is mostly `M2M` early in the chunk and `M3UPI` later, separating mesh-to-memory and mesh-to-UPI uncore blocks.
- Most events are marked `"Experimental": "1"` and `"PerPkg": "1"`, meaning they are package-scoped and likely not treated as stable public metrics.
- Counters are usually `"0,1,2,3"`, but some `M3UPI_RxC_*` bypass/held events use `"0,1,2"`.
- Event identity is encoded by `EventName`, with subevents after a dot, for example `UNC_M2M_TxR_VERT_OCCUPANCY0.AD_AG0` or `UNC_M3UPI_RxC_ARB_NOCRD_VN0.BL_WB`.
- Hardware programming is represented by repeated `EventCode` values with different `UMask` values. Examples include vertical/horizontal ring usage, queue occupancy, inserts, not-empty cycles, NACKs, starvation, arbitration failures, credit pressure, flit generation, and header/data flit transmission stalls.

The visible event families include:

- `UNC_M2M_TxR_HORZ_*`: horizontal CMS transgress egress NACK, occupancy, and starvation events by ring type such as `AD`, `AK`, `AKC`, `BL`, and `IV`.
- `UNC_M2M_TxR_VERT_*`: vertical CMS egress events for ADS use, bypass, queue full/not-empty cycles, inserts, NACKs, occupancy, and starvation, generally split by agent 0/1 and ring type.
- `UNC_M2M_VERT_RING_*_IN_USE`: vertical ring utilization events by direction and even/odd ring.
- `UNC_M2M_WPQ_*` and `UNC_M2M_WR_TRACKER_*`: write pending queue and write tracker flush, credit, full, not-empty, insert, posted/non-posted, occupancy, and mirror-related counters.
- `UNC_M3UPI_AG*_AD/BL_CRD_*`: CMS agent credit acquired/occupancy events, split by agent, ring class, transgress index, and low/high event-code groups.
- `UNC_M3UPI_*_RING_*_IN_USE`: M3UPI horizontal and vertical ring utilization.
- `UNC_M3UPI_RxC_*`: receive/control-side arbitration, credit, ingress queue, flit slotting, flit generation, and header/data flit send-blocking events.

Dependencies are data-schema level rather than source-code imports. The file depends on perf’s PMU event JSON schema recognizing keys like `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, and `EventName`. Integration-wise, these records become named perf events for Ice Lake Xeon uncore PMUs, letting users select symbolic names instead of raw event code/umask pairs.

Risks and anomalies visible in this chunk:

- The chunk starts and ends mid-JSON, so full validity cannot be assessed here.
- Several descriptions appear copy/pasted or inconsistent with names. For example, some `CYCLES_FULL` descriptions say “Not Full”; some `AKC` transgress descriptions mention AD/AK rings; `UNC_M3UPI_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have descriptions saying transgress 4/5.
- Some `BriefDescription` values are generic or missing useful qualifiers, such as repeated “Write Tracker Occupancy” or “Miscellaneous Credit Events”.
- Some public descriptions mention platform strings such as `JKT` or incomplete text like “We really have two rings in --”, suggesting inherited text that may not have been fully adapted.
- Event ordering is not always numeric: transgress `10` appears before `8` and `9` in several `*_1` groups. That may be harmless but can surprise generated documentation or human review.
- Events without `UMask`, such as `UNC_M3UPI_CLOCKTICKS`, rely on default umask handling by perf tooling.

Study notes: treat this as declarative ABI-like data. The most important fields for correctness are `EventName`, `EventCode`, `UMask`, `Unit`, and valid counter masks. Descriptions are useful for users but can contain copy/paste errors; avoid using them as the sole source of semantic truth when correlating with hardware manuals.

### Chunk 3: `chunk-317c061f848a-00003-of-00004`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json` (chunk 3/4)

This chunk is a large slice of the Ice Lake Xeon uncore interconnect PMU event table used by `perf` for JSON-defined event aliases. It is data, not executable logic: each object maps a hardware event selector to a stable `EventName` plus metadata (`EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, descriptions). In this visible region the table is dominated by `M3UPI` and `UPI` units, so its role is to expose socket/package-level UPI mesh, flow-queue, credit, arbitration, starvation, and power/link-layer observability to `perf stat` / `perf list`.

Important visible schema and symbols:
- Repeated keys: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, `PublicDescription`.
- `Unit` partitions the namespace: `M3UPI` covers mesh-stop / transgress / ring-stop internals, while `UPI` covers link-layer port events.
- `Counter` is semantically important ABI-like config: many occupancy events are restricted to counter `0`, while rate/count events usually allow `0,1,2,3`.
- `PerPkg: "1"` appears throughout, signaling package-scoped exposure rather than per-core semantics.
- Event families are encoded in `EventName` prefixes, for example:
  - `UNC_M3UPI_RxC_*`: CMS ingress receive-path queue occupancy, packing misses, VNA credit state.
  - `UNC_M3UPI_RxR_*`: transgress ingress occupancy/inserts/bypass/starvation/credit starvation.
  - `UNC_M3UPI_STALL*`: stalls on missing horizontal transgress credits by agent and transgress index.
  - `UNC_M3UPI_TxC_*`: AD/BL flow queue arbitration failures, not-empty, inserts, occupancy.
  - `UNC_M3UPI_TxR_HORZ_*` / `UNC_M3UPI_TxR_VERT_*`: horizontal and vertical egress usage, bypass, occupancy, fullness, inserts, NACKs, starvation.
  - `UNC_M3UPI_VERT_RING_*_IN_USE`: ring utilization by direction/parity.
  - `UNC_M3UPI_VN0_*`, `UNC_M3UPI_VN1_*`: reserved-credit usage and no-credit conditions.
  - `UNC_UPI_*`: link-level power state, credit, header match, direct packet, bypass-blocked, and PHY/init events.

Dependencies and integration role:
- This chunk depends on the perf PMU-events JSON loader accepting these exact field names and values; `EventCode`/`UMask`/`Counter` are effectively the interface consumed by later alias-generation or runtime parsing.
- The event naming scheme is clearly intended to preserve vendor terminology so higher-level perf tooling and scripts can refer to symbolic aliases instead of raw encodings.
- Several descriptions explicitly document how events should be combined for study, especially occupancy plus inserts or not-empty to derive average queue occupancy or latency.

Visible risks and data-quality concerns:
- `Experimental: "1"` is widespread, so downstream users should treat names/semantics as less stable than mature generic PMU events.
- There are multiple apparent documentation mismatches:
  - `UNC_M3UPI_TxC_BL_ARB_FAIL.VN1_NCB` is described as “VN1 NCS Messages”, and `...VN1_NCS` is described as “VN1 NCB Messages`.
  - Several `UNC_M3UPI_TxC_BL_FLQ_INSERTS.*` descriptions appear swapped relative to `EventName`.
  - Several `UNC_M3UPI_TxC_BL_FLQ_OCCUPANCY.VN1_*` descriptions are swapped between `NCB` and `NCS`.
  - `UNC_M3UPI_TxR_VERT_CYCLES_FULL*` descriptions say “Queue Is Full” but `PublicDescription` text says “was Not Full”, which looks internally inconsistent.
- Some filters that look like “ALL” aliases share the same `UMask` as a narrower subtype, for example `UNC_M3UPI_TxR_HORZ_STARVED.AD_ALL` vs `AD_UNCRD`, and `BL_ALL` vs `BL_UNCRD`; that may be correct vendor encoding, but it is suspicious enough to verify against adjacent chunks or source docs before relying on it.
- `UNC_M3UPI_XPT_PFTCH.LOST_OLD` and `LOST_QFULL` both show `UMask: "0x20"`, implying either an alias overlap or a copy/paste error.
- Some entries have minimal or malformed `PublicDescription` text beginning with `:`, so automated doc extraction may produce low-quality help text.

Study notes:
- Treat this as a taxonomy file: the fastest way to understand it is by event-family prefix and then by suffix dimensions such as `VN0/VN1`, `AD/BL/AK/IV/AKC/TGC`, `AG0/AG1`, `UP/DN`, `EVEN/ODD`.
- For performance-analysis workflows, the most actionable pairings visible here are occupancy + inserts, and not-empty + occupancy, because the descriptions explicitly frame them as latency/queue-depth derivations.
- Counter restrictions matter when designing multiplexed perf runs; several occupancy accumulators are single-counter only.
- Because this is only a partial chunk, conclusions should stay local to the visible event families and not assume completeness of the file’s schema variants or unit coverage.

### Chunk 4: `chunk-317c061f848a-00004-of-00004`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`

This chunk is the tail of a PMU event-description JSON array for Ice Lake Xeon uncore interconnect monitoring. It defines `perf` event metadata for UPI and UBOX units: event names, event codes, counter constraints, unit masks, package scope, and human-readable descriptions.

Important visible schema keys are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and `PublicDescription`. Most entries target `Unit: "UPI"` with counters `0,1,2,3`; later entries target `Unit: "UBOX"` with counters `0,1` or the fixed counter `FIXED`. `PerPkg: "1"` marks package-scoped uncore events. `Experimental: "1"` appears on many lower-level or less stable events.

The UPI events cover receive and transmit link behavior. Receive-side symbols include `UNC_UPI_RxL_BYPASSED.SLOT{0,1,2}`, CRC/LLR events, credit-consumption events for `VN0`, `VN1`, and `VNA`, received flit classification under `UNC_UPI_RxL_FLITS.*`, Rx queue inserts/occupancy, and slot-bypass events. Transmit-side symbols include L0/L0p power-cycle events, `UNC_UPI_TxL_BASIC_HDR_MATCH.*` message-class/opcode match events, Tx flit bypass/insert/occupancy events, sent flit classification under `UNC_UPI_TxL_FLITS.*`, and VNA credit-return events.

The UBOX events cover package-level uncore box activity: fixed `UNC_U_CLOCKTICKS`, interrupt/message receipt events under `UNC_U_EVENT_MSG.*`, lock/split-lock cycles, M2U miscellaneous queue/credit states, PHOLD cycles, DRNG-related RACU events for `RDRAND`/`RDSEED`, and generic RACU requests.

Dependencies are data-schema rather than code-level: this file depends on the `perf` PMU event table machinery understanding these JSON keys and translating `EventCode`/`UMask`/`Unit`/`Counter` into usable event aliases. It also depends on hardware-specific Ice Lake Xeon uncore PMU semantics; the descriptions explicitly reference UPI flits, slots, virtual networks, L0/L0p power states, link-layer control packets, and package-level UBOX counters.

Integration role: this is ABI/tooling-facing metadata for `perf list`/`perf stat` style usage. Event aliases such as `UNC_UPI_TxL_FLITS.ALL_DATA` let users request hardware counters without manually encoding raw uncore event selectors. `PublicDescription` provides documentation surfaced by tooling.

Risks and caveats: the chunk begins mid-object, so the first visible text is not standalone JSON by itself. Many events are marked experimental. Several events share the same `EventCode` with different `UMask` values, so correctness depends on preserving exact masks. Some descriptions specify composable mask behavior, especially flit slot/type masks and `BASIC_HDR_MATCH` bit fields; misinterpreting these as independent simple events could produce misleading counts. Some entries lack `PublicDescription`, leaving only terse internal-style names.

Study notes: understand `EventCode` as the base hardware selector and `UMask` as the subevent/filter selector. For flit events, slot masks and type masks interact. For `BASIC_HDR_MATCH`, the description defines named UMask bit fields for message class, opcode, locality, data/non-data header, and slot form. For latency analysis, compare bypass, insert, and occupancy events together; the descriptions explicitly suggest using inserts plus occupancy or not-empty cycles to estimate buffer lifetime or average occupancy.
