# Chunk Research: chunk_6a977c7a135c_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`
Line range: 1-6509

## Scope

This chunk is the first large portion of the Sapphire Rapids x86 perf PMU event table for uncore interconnect hardware. The source is a JSON array of event descriptor objects consumed by perf's PMU event generation path, not executable C code. Lines 1-6505 contain 620 complete event objects; lines 6506-6509 begin the next object, `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`, but the object's `EventName`, `UMask`, `Unit`, closing brace, and following entries continue after this chunk.

The complete records in this range cover five uncore PMU units:

- `IRP`: 54 events for IIO request path/cache, FAF, snoop responses, transactions, and transmit queues.
- `M2M`: 186 events for mesh-to-memory clocks, direct-to-core/direct-to-UPI behavior, directory lookup/update state transitions, IMC read/write breakdowns, prefetch CAM, trackers, tags, target credits, and WPQ pressure.
- `M3UPI`: 324 events and the largest visible family, covering CHA credits, direct sends, arbiter/bypass/credit/flow queues, RxC/TxC/TxR/TxS behavior, UPI/link-facing queues, writeback occupancy comparisons, and XPT prefetch losses.
- `MDF`: 14 events for CRS transmit request inserts, V-EMIB/SBO bounce cycles, and distress-signal assertion.
- `UPI`: 42 complete events for UPI clocks, direct packet attempts, VNA flow-queue credits, link power states, M3 bypass/RxQ blocking, request slot 2 classes, and receive-lane flit types.

## APIs And Data Contracts

Each complete object is a perf event descriptor with the common schema keys `EventName`, `EventCode`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`. Most also carry `UMask`; many carry `PublicDescription`; most are marked `"Experimental": "1"`.

The event descriptor fields are interpreted by `tools/perf/pmu-events/jevents.py`:

- `Unit` selects the PMU namespace. For these non-core units, `jevents.py` maps values such as `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI` to perf PMU names of the form `uncore_<unit-lowercase>`.
- `EventName` becomes the lower-case perf event name.
- `EventCode` becomes the base `event=` selector. Several event families intentionally share one event code and differ by masks.
- `UMask` maps to `umask=` when nonzero.
- `PortMask` maps to `ch_mask=` and `FCMask` maps to `fc_mask=` when nonzero. In this chunk, 15 complete records include both keys, but all visible values are `0x00000000`, so they are metadata-preserving no-ops for generated config strings.
- `BriefDescription` and `PublicDescription` become short and long descriptions.
- `PerPkg` is always `"1"` in the complete objects here, indicating package-scope aggregation for these uncore events.
- `Counter` constrains legal programmable counters. Visible values are `0`, `0,1`, `0,1,2`, and `0,1,2,3`.

There are no metric descriptors in this chunk: no `MetricName`, `MetricExpr`, `MetricGroup`, or `ScaleUnit` keys appear in lines 1-6509. The chunk provides raw event definitions only.

## Control Flow

The file itself has no runtime branches or functions. The effective control flow is data-driven:

1. The perf PMU event build tooling parses this JSON array as part of the Sapphire Rapids event map.
2. For each event object, `jevents.py` canonicalizes the event code and optional masks into a perf config string.
3. The generated PMU event table exposes names and descriptions to `perf list` and allows users to request events by name.
4. At measurement time, the perf uncore PMU driver programs the selected uncore unit and counter using the generated `event=`, `umask=`, and optional filter fields.

Within this chunk the event ordering is organized by hardware block and event family rather than by one global numeric event code. Related entries commonly share an `EventCode` and use different `UMask` values for subevents. Examples include `UNC_I_SNOOP_RESP.*` sharing `IRP` event code `0x12`, `UNC_M2M_IMC_READS.*` sharing `M2M` event code `0x24`, `UNC_M2M_IMC_WRITES.*` sharing `M2M` event code `0x25`, and many `UNC_M3UPI_*` families sharing an event code with per-subevent masks.

## State And Data Shape

The persistent "state" encoded by this chunk is the event catalog for Sapphire Rapids uncore interconnect PMUs. Important state dimensions are:

- Hardware unit state: `Unit` partitions events across `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`.
- Counter availability: `IRP` events use counters `0,1`; most `M2M`, `MDF`, and `UPI` events use counters `0,1,2,3`; many `M3UPI` events are restricted to counter `0`; some M3UPI groups use `0,1,2` or `0,1,2,3`.
- Package aggregation: all complete records specify `PerPkg: "1"`.
- Experimental exposure: 597 of the 620 complete records are marked experimental. The 23 unmarked events include primary clocktick and a small number of more stable top-level events.
- Event-code reuse: there are 95 unique event-code values across the 620 complete records. Reuse is expected because masks select subevents.
- Optional descriptions: 354 complete records include `PublicDescription`; the rest rely on `BriefDescription` only, and in many experimental records the brief description is just the event name.

The chunk starts at the opening `[` of the JSON array and covers complete object boundaries until `UNC_UPI_RxL_ANY_FLITS.SLOT2` closes at line 6505. The next object starts at line 6506, so consumers must parse the full file rather than this chunk alone.

## Event Families

### IRP, Lines 2-528

The `IRP` records define request-path occupancy, clockticks, FAF events, IRP all-insert counts, miscellaneous timeout/slow-path events, snoop response classes, inbound write-prefetch transactions, TxC egress allocation/full/occupancy events, TxR2 stall credit cycles, and TxS outbound data/request events.

Key patterns:

- Occupancy and insert events are paired in several places, allowing average occupancy/latency derivations outside this raw event file.
- `UNC_I_MISC0.*`, `UNC_I_MISC1.*`, and `UNC_I_SNOOP_RESP.*` are mask families with shared event codes and different `UMask` filters.
- Several IRP events are experimental and have terse descriptions, so their precise semantics must be validated against hardware documentation or adjacent generated event metadata.

### M2M, Lines 529-2420

The `M2M` records cover mesh-to-memory behavior. The visible families include:

- Clockticks: `UNC_M2M_CLOCKTICKS` and `UNC_M2M_CMS_CLOCKTICKS`.
- Direct routing: direct-to-core and direct-to-UPI attempts, override cases, not-taken reasons, and directory-state constraints.
- Directory state: hit, miss, lookup, and update events with clean/dirty and A/I/P/S state variants.
- IMC traffic: large `UNC_M2M_IMC_READS.*` and `UNC_M2M_IMC_WRITES.*` groups split by channel, traffic type, DDR/PMM/NM targets, full/partial writes, ISOCH, TGR source, and other filters.
- Prefetch CAM and response behavior: demand drops, merges/no-merges, inserts, occupancy, response misses, and RxC dealloc/occupancy.
- Trackers, write queues, tags, and credits: tracker insert/occupancy, write tracker posted/nonposted events, WPQ flush and credit pressure, tag hit/miss, and TGR AD/BL credits.

The largest event-code mask families in this chunk are in this block: `UNC_M2M_IMC_WRITES.*` has 35 complete variants at event code `0x25`, `UNC_M2M_IMC_READS.*` has 27 variants at event code `0x24`, and `UNC_M2M_DIRECTORY_UPDATE.*` has 21 variants at event code `0x21`.

### M3UPI, Lines 2421-5928

`M3UPI` is the largest section in this chunk. It describes events at the mesh-to-UPI interface, including CHA credit-empty signals, M2/M3 ingress and egress pressure, receive and transmit credit accounting, flow queues, direct send behavior, arbitration, UPI-facing lanes, virtual networks, and XPT prefetch losses.

The section uses many repeated hardware concepts:

- Message classes such as AD, AK, AKC, BL, IV, DRS, NCB, NCS, VNA, WB, REQ, RSP, and SNP.
- Virtual network and slot qualifiers such as `VN0`, `VN1`, `S0`, `S1`, and `S2`.
- Credit and occupancy views such as `CREDITS_EMPTY`, `CRD_OCC`, `FLOWQ`, `FULL`, `EMPTY`, `INSERTS`, and `OCCUPANCY`.
- Arbitration and bypass outcomes such as failed arbitration, bypass, lost arbitration, lost old, and queue-full loss.

Many `M3UPI` records are restricted to `Counter: "0"`, which is a practical scheduling constraint for perf event grouping. Combining several counter-0-only events from this family in one group may fail or require multiplexing.

### MDF, Lines 5929-6083

The `MDF` records are a compact set for mesh data fabric/SBO behavior. They include CRS TxR insert filters for AD bounceable, AD credited, AK, AKC, BL bounceable, BL credited, and IV; CRS TxR vertical bounce cycles for AD, AK, AKC, BL, and IV; and fast/distress assertion cycles for AD and BL credit conditions.

All complete MDF records are experimental, package-scoped, and use counters `0,1,2,3`.

### UPI, Lines 6084-6505 Complete Plus Partial Start At 6506

The complete `UPI` records in this chunk begin with `UNC_UPI_CLOCKTICKS`, direct packet attempt filters, VNA-flow-queue credit events, L1/L0/L0p power-cycle events, M3 bypass and RxQ block reasons, L1 request ACK/NACK counts, request slot 2 classes, and receive-lane flit-type counters through `UNC_UPI_RxL_ANY_FLITS.SLOT2`.

The next family, `UNC_UPI_RxL_BASIC_HDR_MATCH.*`, starts at line 6506 but is not complete within this chunk. Its visible fields show that it matches UPI receive-path headers and begins with `EventCode: "0x05"`; its event name and masks continue after line 6509.

## Dependencies

This chunk depends on external perf infrastructure for meaning and use:

- `tools/perf/pmu-events/jevents.py` parses the JSON, maps `Unit` to PMU names, canonicalizes `EventCode`, and converts masks into perf event configuration terms.
- The generated `pmu-events.c` output and associated perf event tables are build artifacts, not stored in this source chunk.
- Runtime programming depends on the Linux perf uncore PMU drivers for Sapphire Rapids, which interpret `event`, `umask`, `ch_mask`, `fc_mask`, `Counter`, and package scope against hardware registers.
- The top-level Sapphire Rapids map files select this JSON file for the relevant CPU model. That selection logic is outside this chunk.
- Hardware semantics for IRP, M2M, M3UPI, MDF, UPI, virtual networks, message classes, channel masks, and fabric credit behavior are defined by Intel uncore PMU documentation and driver register definitions outside this JSON data.

## Risks And Edge Cases

- The requested range ends mid-object. Lines 6506-6509 alone are not valid JSON and should not be processed independently as a complete event.
- Event-code collisions are intentional but risky for manual edits. Changing a `UMask`, removing it, or moving an event across units can alias a different hardware subevent.
- Counter constraints are significant. In particular, many `M3UPI` events are `Counter: "0"` only; generated metadata may list the event successfully even though runtime grouping can be constrained by limited compatible counters.
- Most complete records are experimental. Tools should expose them consistently, but their names/descriptions may be less stable and their descriptions are often sparse.
- Several descriptions are duplicated or minimal. For example, some `BriefDescription` values are just the event name, which weakens `perf list` usability and makes semantic validation depend on external documentation.
- Optional `FCMask` and `PortMask` appear with zero values. Because `jevents.py` suppresses zero fields, these do not affect generated config strings; a future nonzero edit would affect generated event programming.
- Case varies in hexadecimal strings, such as `0x1c` and `0x1C`. The parser canonicalizes numeric values, but reviews and diffs can be harder to reason about when casing changes without semantic change.
- Derived usage such as average occupancy, queue latency, or bandwidth is not encoded here as metrics. Users must combine raw events correctly, and this file gives no `MetricExpr` guidance.

## Unresolved Cross-Chunk References

- The `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object that begins at line 6506 continues into the next chunk and must be merged with subsequent lines to understand its full descriptor.
- Remaining `UNC_UPI_RxL_BASIC_HDR_MATCH.*` variants and later UPI event families are outside this requested range.
- The final closing `]` of the JSON array is outside this chunk, so whole-file validity depends on later chunks.
- The PMU event map that includes this file for Sapphire Rapids is outside this chunk.
- The generated C representation of these events and runtime uncore PMU driver behavior are outside this chunk.
- Intel hardware documentation is needed to validate the precise meanings of message-class abbreviations and fabric-specific terms such as M3UPI, MDF, CRS, VNA, CISGRESS, XPT, TGR, and SBO.
