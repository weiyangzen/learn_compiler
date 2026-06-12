# Chunk Research: chunk_0b7c1e9d77b5_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`

Line range: 1-6509

## Scope

This chunk is the opening portion of a Linux perf PMU events JSON file for Intel Emerald Rapids uncore interconnect events. It starts the top-level JSON array and contains 621 complete event objects plus the first three fields of the next event object. The chunk covers event definitions for `IRP`, `M2M`, `M3UPI`, `MDF`, and the beginning of `UPI`.

No `MetricName`, `MetricExpr`, `MetricGroup`, or `ScaleUnit` entries are visible in this range. The exposed API surface is therefore the static perf PMU event table schema consumed by the perf pmu-events generator, not callable code.

## API Surface

Each complete record is a JSON object describing one perf event. The visible schema fields are:

- `EventName`: public symbolic event selector used by perf users and generated PMU tables.
- `EventCode`: hexadecimal hardware event select value.
- `UMask`: hexadecimal unit-mask/filter value for most subevents.
- `Counter`: allowed uncore counter indexes, commonly `0,1`, `0,1,2,3`, or only `0` for many `M3UPI` pipeline events.
- `Unit`: uncore PMU block name. Visible values are `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`.
- `PerPkg`: set to `"1"` on nearly all complete records, indicating package-scoped uncore accounting.
- `Experimental`: present on most records in this chunk, marking event descriptions as experimental in the generated perf metadata.
- `BriefDescription` and sometimes `PublicDescription`: human-facing descriptions used by `perf list` and related tooling.

Visible complete event counts by `Unit`:

- `IRP`: 54 complete events, lines 1-531.
- `M2M`: 186 complete events, lines 534-2423.
- `M3UPI`: 324 complete events, lines 2426-5932.
- `MDF`: 14 complete events, lines 5935-6086.
- `UPI`: 42 complete events completed by line 6505.

The chunk ends after `EventCode` for the next `UPI` object, so that trailing record is incomplete here and must not be counted as complete in isolation.

## Event Families

`IRP` lines 1-531 define inbound request path and IIO-related counters:

- Cache and queue occupancy/cycle events such as `UNC_I_CACHE_TOTAL_OCCUPANCY.MEM`, `UNC_I_CLOCKTICKS`, FAF full/insert/occupancy/transaction events, and IRP inbound/outbound insert masks.
- Miscellaneous fast/slow path, secondary insert, lost-forward, and received-valid/invalid events.
- Snoop response events grouped by hit/miss, MESI state, and snoop operation classes.
- Egress queue and credit stall events for `TxC`, `TxR2`, and `TxS` paths.

`M2M` lines 534-2423 define memory-to-memory and memory controller interconnect events:

- Clockticks and CMS clockticks.
- Direct-to-core and direct-to-UPI taken/not-taken/override events, including directory-state, credit, CISGRESS, egress, non-CISGRESS, and PMM-hit filters.
- Directory hit, lookup, miss, and update families. These include clean/dirty state filters and state-transition filters such as `A2I`, `A2S`, `I2A`, `I2S`, `S2A`, and `S2I`.
- IMC read/write families covering channel 0, channel 1, all channels, normal/isochronous traffic, TGR-origin traffic, NMCache/NM1LM, PMM, and DDR-as-cache/memory modes.
- Prefetch CAM insert/drop/merge/no-merge/occupancy/response-miss/dealloc events.
- Tracker, write tracker, WPQ, TGR credit, tag hit/miss, and RxC AD insert/occupancy events.

`M3UPI` lines 2426-5932 is the largest visible section and describes bridge traffic between M3 and UPI:

- Credit-empty events for CHA AD and M2 BL destinations.
- Direct send and egress ordering events.
- Multi-slot flit receive events over AD, AK, and BL slots.
- Receive pipeline arbitration families for lost arbitration, no remote credits, unable-to-request, bypass, credit occupancy, cycles not empty, data/header flit generation, flits sent/not sent, held states, packing misses, VNA credit usage, and prefetch flow.
- Transmit pipeline queue families for AD/AK/BL arbitration failures, flow queue bypass, queue-not-empty cycles, inserts, occupancy, and writeback occupancy.
- Peer credit events, virtual network credit used/no-credit families for VN0 and VN1, writeback pending/occupancy comparison events, and XPT prefetch lifecycle events.

`MDF` lines 5935-6086 define mesh/data fabric CRS transmit-ring and distress counters:

- `UNC_MDF_CRS_TxR_INSERTS.*` for AD/AK/AKC/BL/IV credited or bounceable insert classes.
- `UNC_MDF_CRS_TxR_V_BOUNCES.*` for cycles where vertical-ring messages bounce at SBO ingress by traffic class.
- `UNC_MDF_FAST_ASSERTED.*` for distress-signal assertion cycles on AD bounceable and BL credited paths.

`UPI` starts at line 6089 and continues through the chunk boundary:

- `UNC_UPI_CLOCKTICKS`, direct packet attempt filters, VNA credit shortage filters, L1/L0/L0p/link-init power-state cycles, L1 request/NAck events, M3 bypass/RXQ/credit-return blocked events, request-slot2 filters, and receive-link flit-class counters.
- The complete receive-link any-flits family in this chunk includes data, link-layer credit/control/null, protocol header, and slot0/slot1/slot2 masks.

## Control Flow

There is no executable control flow in this JSON file. Build-time control flow is data-driven:

1. The perf PMU-events tooling reads the JSON array for the Emerald Rapids model directory.
2. Each object is parsed as an event definition.
3. `Unit`, `EventCode`, `UMask`, `Counter`, and package flags become generated event metadata.
4. Description fields become user-visible documentation in perf event listings.
5. At runtime, perf resolves an event name to its generated encoding and programs the corresponding uncore PMU counter subject to `Counter` and `Unit`.

The ordering inside the chunk is grouped by uncore block and event family. Families often share a single `EventCode` while varying `UMask`, which is important for generated table compactness and for reviewers checking mutually exclusive or aggregating masks.

## State And Data Semantics

All state represented here is declarative hardware counter metadata. Important state dimensions visible in the chunk include:

- Package scope via `PerPkg: "1"`.
- Counter constraints via `Counter`. Some `M3UPI_RxC*`, credit, VN, writeback, and XPT prefetch events are constrained to counter `0`, while most `M2M`, `MDF`, and `UPI` events use counters `0,1,2,3`; `IRP` uses `0,1`.
- Experimental status via `Experimental: "1"`, which is frequent and signals that descriptions/availability may be less stable.
- Traffic classes and virtual networks encoded in event suffixes and masks: AD, AK, AKC, BL, IV, REQ, SNP, RSP, WB, NCB, NCS, VNA, VN0, and VN1.
- Memory-mode and target state encoded in M2M suffixes: PMM, NMCache, NM1LM, DDR-as-cache, DDR-as-memory, clean/dirty directory states, and A/I/S/P directory states.
- Link power state semantics in UPI power events: L0, L0p, L1, PHY initialization, L1 request, and L1 NAck.

Because no metrics are visible, this chunk does not define derived formulas or dependencies between event values. Any ratios or higher-level metrics must come from another file or chunk.

## Dependencies

Primary dependencies are repository-local perf PMU-events infrastructure:

- `sources/linux/tools/perf/pmu-events/jevents.py` parses JSON event files and emits generated event tables.
- `sources/linux/tools/perf/pmu-events/models.py`, `metric.py`, and related pmu-events helpers define the accepted data model for fields such as `EventName`, `EventCode`, `UMask`, descriptions, and metrics.
- `sources/linux/tools/perf/pmu-events/Build` and architecture map files decide which model directories are included in a perf build.
- Runtime consumers are perf commands that list and resolve generated PMU events for the target CPU model and uncore PMU units.

This file also depends on the surrounding JSON array remaining syntactically valid across chunk boundaries. The chunk by itself is not a standalone JSON document because it ends in the middle of an object.

## Risks

- The chunk boundary cuts through the event beginning at lines 6506-6509. Any chunk-local parser will fail unless it is aware that this is a partial slice.
- Event descriptions are inconsistent in quality. Some `BriefDescription` fields are just the event name, while others have richer `PublicDescription` text. Generated user docs will inherit that inconsistency.
- Most visible records are marked `Experimental`, so downstream users should not assume long-term naming or semantic stability.
- Several families use dense bitmask variants under the same `EventCode`; a wrong `UMask` changes the measured traffic class while leaving the name superficially similar.
- Counter constraints are easy to lose during transformations. In particular, many `M3UPI` events specify only counter `0`, unlike broader `0,1,2,3` blocks.
- The file contains package-level uncore events. Tools or documentation that present them like per-core events would mislead users about aggregation scope.
- Public descriptions reference hardware terminology such as CBox, SMI3, BGF, TGR, PMM, VNA, VN0/VN1, NCB/NCS, and UPI link power states; these are not defined locally in the chunk.

## Unresolved Cross-Chunk References

- The incomplete object starting at line 6506 is `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` based on the following line after this chunk, but within the requested range only `BriefDescription`, `Counter`, and `EventCode` are visible. Its `EventName`, `PublicDescription`, `UMask`, `Unit`, `PerPkg`, and `Experimental` fields must be read from the next chunk.
- The `UPI` section clearly continues after this chunk with more receive-link header-match events. Whole-file research should merge those with the complete `UPI` families started here.
- The top-level JSON array closing bracket is outside this chunk.
- Any model mapping that associates the `emeraldrapids` directory with CPU identifiers is outside this file and likely in a map file elsewhere under `pmu-events/arch/x86`.
- Hardware glossary definitions for abbreviations used in event names and descriptions are not present in this chunk.

