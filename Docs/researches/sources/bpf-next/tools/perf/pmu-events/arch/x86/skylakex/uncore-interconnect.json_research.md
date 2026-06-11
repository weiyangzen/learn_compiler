# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json/chunk-201d2e375bda-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json/chunk-201d2e375bda-00002-of-00003_research.md` |
| 3 | 524288-603253 | `Docs/researches/chunks/sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json/chunk-201d2e375bda-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-201d2e375bda-00001-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

This chunk is a partial JSON PMU event table for SkylakeX uncore interconnect performance events. It defines event metadata consumed by perf-style PMU event tooling: event names, event/select codes, unit masks, valid counters, package scope, and human descriptions.

Important schema keys visible here:

- `EventName`: public symbolic event name, mostly `UNC_I_*`, `UNC_M2M_*`, and `UNC_M3UPI_*`.
- `EventCode`: hardware event selector, usually hex strings such as `0x10`, `0x80`, `0xA7`.
- `UMask`: unit mask selecting sub-events; many families share an `EventCode` and differ only by `UMask`.
- `Unit`: uncore PMU block, notably `IRP`, `M2M`, and `M3UPI`.
- `Counter`: allowed counter indexes, commonly `0,1`, `0,1,2,3`, or narrower cases like `0`.
- `PerPkg`: package-scoped events; all visible entries set `"1"`.
- `Experimental`: marks many events as experimental.
- `Deprecated`: present on older RPQ/WPQ credit events that point to replacement event names.

The visible event families cover IRP inbound/outbound/cache/coherency activity, M2M mesh-to-memory queues, credits, rings, directory lookups/updates, iMC reads/writes, trackers, and M3UPI equivalents for UPI-facing mesh behavior. Repeated naming patterns encode dimensions such as agent (`AG0`, `AG1`), transgress index (`TGR0`-`TGR5`), channel (`CH0`-`CH2`), ring type (`AD`, `AK`, `BL`, `IV`), direction (`HORZ`, `VERT`, `UP`, `DN`, `LEFT`, `RIGHT`), and queue state (`INSERTS`, `OCCUPANCY`, `CYCLES_FULL`, `CYCLES_NE`, `NO_CREDIT_*`, `STARVED`).

Dependencies are data-level rather than code-level: this file depends on the expected PMU event JSON schema and on consumers preserving string-valued numeric fields. It is ABI/tooling-relevant because event names, masks, counter constraints, and deprecation markers become user-visible perf event selectors.

Integration role: as an architecture/model-specific event catalog under `tools/perf/pmu-events/arch/x86/skylakex`, it supplies SkylakeX uncore interconnect event definitions for perf’s event lookup/generation path. The `Unit` field determines which uncore PMU block the event belongs to, while `EventCode` plus `UMask` determine the hardware programming value.

Risks and sharp edges:

- This is chunk `00001-of-00003`; it ends mid-object at an `EventName` field, so this excerpt is not standalone valid JSON.
- Many events are marked `Experimental`; downstream tools or users should treat names/semantics as less stable.
- Deprecated entries remain present and point to replacements; tooling should preserve `Deprecated` handling.
- Some descriptions contain typos or odd wording, e.g. `PCIDCAHin5t`, “prefect queue,” and descriptions saying “Not Full” for `CYCLES_FULL`.
- Similar names differ subtly, such as `CRD` vs `CREDITS`, `CHN` vs `CH`, `M2M` vs `M3UPI`; consumers should match exact strings.
- Some events omit `UMask` or even `EventCode` in visible data, for example `UNC_M2M_CLOCKTICKS` lacks `EventCode`; consumers must tolerate model-specific clocktick conventions if supported.
- Composite masks like `0x7e`, `0x88`, `0xa0`, and `0x3` encode combined conditions and should not be normalized without schema knowledge.

Study notes: read this file as a declarative hardware-event catalog, not executable logic. Useful patterns are pairs of `INSERTS` plus `OCCUPANCY` for average residency/latency-style analysis, `CYCLES_FULL`/`CYCLES_NE` for queue pressure, and credit/starvation events for ring or mesh bottleneck diagnosis. The M2M and M3UPI sections intentionally mirror many CMS/ring event families with different counter availability.

### Chunk 2: `chunk-201d2e375bda-00002-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

**Purpose:** Partial JSON event table for Skylake-X uncore interconnect PMU events, specifically many `M3UPI` events. The entries describe hardware performance counters for UPI/mesh ingress, egress, arbitration, credit, flit, ring, bypass, starvation, and occupancy behavior.

**Important symbols/configuration:** Each visible event object uses fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `BriefDescription`, and sometimes `PublicDescription`. All visible events use `Unit: "M3UPI"` and most are `PerPkg: "1"` plus `Experimental: "1"`. Counters are usually `0,1,2`, but some occupancy/snoop fanout events are restricted to `Counter: "0"`.

**Major visible event families:**
- `UNC_M3UPI_RING_*`: horizontal/vertical ring bounces, sink starvation, source throttle.
- `UNC_M3UPI_RxC_*`: receive-side arbitration, credit occupancy, ingress queues, flit generation/slotting, packing misses, VNA credits, SMI3 prefetch handling.
- `UNC_M3UPI_RxR_*`: transgress ingress allocations, occupancy, bypass, credit starvation, busy starvation.
- `UNC_M3UPI_STALL_NO_TxR_*`: stalls waiting for horizontal transgress credits by AD/BL agent and transgress index.
- `UNC_M3UPI_TxC_*`: transmit-side AD/BL/AK FlowQ activity, speculative arbitration, arbitration failures, snoop fanout.
- `UNC_M3UPI_TxR_*`: vertical/horizontal CMS egress occupancy, inserts, not-empty/full cycles, bypass, NACKs, ADS use, starvation.
- `UNC_M3UPI_UPI_PEER_*`: peer AD/BL credit-empty states.
- `UNC_M3UPI_VERT_RING_*`: vertical AD/AK/BL/IV ring in-use counters.
- `UNC_M3UPI_VN0_CREDITS_USED.*`: VN0 credit consumption by message class.

**Dependencies/integration role:** This is declarative PMU metadata. The path places it under perf’s `pmu-events` architecture data, so its role is to let tooling map human-readable event names to raw uncore event encodings (`EventCode` plus `UMask`) and counter constraints. The schema is plain JSON object entries; correctness depends on exact strings and numeric encodings matching hardware documentation.

**Risks/edge cases:** This chunk begins and ends mid-file, so JSON validity cannot be assessed from the excerpt alone. Several visible descriptions appear mismatched with names, for example BL insert/credit-empty entries whose `BriefDescription` labels mention different message classes than their `EventName`. Some descriptions also appear copy-pasted or inconsistent, such as VN0 occupancy descriptions referencing VN1, and vertical “full” descriptions saying “Not Full.” Consumers may not care, but user-facing perf help text can become misleading.

**Study notes:** The naming convention encodes hierarchy: unit prefix `UNC_M3UPI`, block direction like `RxC`, `RxR`, `TxC`, `TxR`, then event family, then a qualifier after `.`. `EventCode` groups a family, while `UMask` selects subconditions such as VN, ring type, message class, agent, or transgress index. Occupancy, inserts, and cycles-not-empty events are intended to be paired for derived metrics such as average queue occupancy or latency, as stated in several `PublicDescription` fields.

### Chunk 3: `chunk-201d2e375bda-00003-of-00003`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`

Partial JSON view of Skylake-X uncore interconnect PMU event definitions for `perf` tooling. This chunk contains data records mapping user-facing `EventName` strings to hardware event selectors: `EventCode`, optional `UMask`, eligible `Counter` set, `Unit`, and flags such as `PerPkg`, `Experimental`, and `Deprecated`.

Important visible units are `M3UPI`, `M2M`, `UPI`, and `UBOX`. Major event families include M3UPI VN0/VN1 credit use and no-credit cycles; UPI clock ticks, direct attempts, flow queue and bypass blockage, Rx/Tx power-state cycles, Rx/Tx header match filters, flit counts, CRC/LLR retry signals, Rx/Tx buffer insert/occupancy events, VNA credit return events; and UBOX fixed clock, event-message, lock, DRNG, PHOLD, and RACU request events.

Key configuration fields are string-encoded numeric values such as `"EventCode": "0x5E"` and `"UMask": "0x10"`, plus counter masks like `"Counter": "0,1,2,3"` or `"Counter": "FIXED"`. `PerPkg: "1"` marks package-scoped uncore events throughout the visible chunk. `Deprecated: "1"` entries preserve older event names while pointing users toward replacements in `BriefDescription`.

Integration role is ABI/tooling-relevant: event names such as `UNC_UPI_TxL_FLITS.ALL_DATA` and `UNC_U_CLOCKTICKS` are stable symbolic handles that perf can expose while programming low-level uncore PMU encodings. The `Deprecated` aliases are especially compatibility-sensitive because scripts may still reference old names.

Risks and study notes:
- The chunk begins mid-object, so JSON validity and full context depend on earlier bytes.
- Several descriptions appear copy/paste-heavy and potentially inconsistent: for example some `EventName` suffixes like `.NCB`, `.NCS`, and `.WB` have descriptions mentioning different message classes.
- Many events are marked `Experimental`, so consumers should avoid treating all definitions as equally stable.
- Header/flit events use composable masks; study `UMask` bits carefully before combining or comparing derived metrics.
- Buffer allocation/occupancy events are intended to be paired for latency/queueing analysis, per their descriptions.
