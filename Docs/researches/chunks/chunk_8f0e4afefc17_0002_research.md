# Chunk Research: chunk_8f0e4afefc17_0002

Source: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`
Line range: 6274-11877

## Scope

This chunk is a middle slice of the Skylake-X uncore interconnect PMU event table. It contains declarative JSON event records for the `M3UPI` unit, mostly covering mesh/ring, RxC, RxR, TxC, TxR, UPI-peer-credit, vertical-ring-in-use, and the beginning of VN0 credit-use event families.

The slice is not aligned to JSON object boundaries. It starts at lines 6274-6279 in the tail of a previous `UNC_M3UPI_RING_BOUNCES_HORZ.AK` record whose `EventName` and leading fields are outside this chunk, and it ends at line 11877 inside `UNC_M3UPI_VN0_CREDITS_USED.WB`, before that record's trailing `UMask`, `Unit`, and object close.

## APIs And Data Model

- The file is JSON PMU metadata consumed by Linux perf's pmu-events pipeline, not executable C. Each object acts as an event-definition API surface exposed through perf event names such as `UNC_M3UPI_RxC_ARB_LOST_VN0.AD_REQ`.
- Visible fields follow the standard perf event JSON schema:
  - `EventName`: public symbolic name selected by perf users and tools.
  - `EventCode`: low-level hardware event selector, shared by a family of variants.
  - `UMask`: subevent selector for channel, virtual network, agent, queue, slot, or condition.
  - `BriefDescription` and usually `PublicDescription`: user-facing documentation.
  - `Counter`: allowed hardware counter set, usually `0,1,2`; the `STALL_NO_TxR_HORZ_CRD_*` family uses counter `0`.
  - `Unit`: all visible `Unit` entries are `M3UPI`.
  - `PerPkg`: package-scoped uncore event marker.
  - `Experimental`: all complete visible event families in this chunk are marked experimental.
- There are 513 visible `EventName` lines in the requested range. Because the range starts and ends inside records, aggregate field counts do not correspond exactly to complete event-object counts.

## Event Families

- Ring bounce and starvation, lines 6274-6440: horizontal and vertical ring bounce events, sink-starvation events, and `UNC_M3UPI_RING_SRC_THRTL`. The visible complete records include horizontal `BL`/`IV`, vertical `AD`/`AK`/`BL`/`IV`, horizontal sink starvation for `AD`/`AK`/`AK_AG1`/`BL`/`IV`, and vertical sink starvation for `AD`/`AK`/`BL`/`IV`.
- RxC arbitration, lines 6449-6977: `ARB_LOST`, `ARB_NOAD_REQ`, and `ARB_NOCRED` split across `VN0` and `VN1`, each with `AD_REQ`, `AD_RSP`, `AD_SNP`, `BL_NCB`, `BL_NCS`, `BL_RSP`, and `BL_WB` variants. `ARB_MISC` adds parallel AD/BL wins, no-progress cases, and VN0/VN1 parallel-bias events.
- RxC bypass/collision/credit, lines 6988-7285: bypass reasons, collision events per virtual network and message class, credit miscellaneous events, and credit occupancy events such as `D2K_CRD`, `FLITS_IN_FIFO`, `P1P_TOTAL`, `TxQ_CRD`, and `VNA_IN_USE`.
- RxC queue activity and flit generation, lines 7296-7906: non-empty cycles, data/flit not-sent reasons, BL flit-generation stalls, flits sent by message/slot count, BL slotting conditions, header-generation conditions, and flit-not-sent outcomes.
- RxC held, inserts, occupancy, packing miss, SMI3 prefetch, and VNA credit, lines 7917-8573: held-message reasons, inserts and occupancy by `VN0`/`VN1` and message class, packing misses, SMI3 prefetch lifecycle events, and VNA credit state/correction/use events.
- RxR events, lines 8584-8892: busy-starved, bypass, credit-starved, inserts, and occupancy for ring receive-side channels. Variants distinguish bounce traffic (`*_BNC`), credit traffic (`*_CRD`), AK, BL, IV, and a visible `IFV` credit-starved variant.
- TxR horizontal credit stalls, lines 8903-9156: no-TxR-horizontal-credit stalls for AD/BL, agent group `AG0`/`AG1`, and target groups `TGR0` through `TGR5`. These records use `Counter: "0"` rather than the common `0,1,2`.
- TxC events, lines 9167-10391: AD and BL arbitration failures, FLQ bypass, FLQ cycles non-empty, FLQ inserts, FLQ occupancy, snoop-filter groups, speculative arbitration credit/new-message/no-other-pending events, and AK FLQ insert/occupancy single events.
- TxR horizontal events, lines 10402-10886: horizontal ring ADS used, bypass, full cycles, non-empty cycles, inserts, NACK, occupancy, and starved conditions. Variants cover AD/AK/BL/IV bounce and credit classes as applicable.
- TxR vertical events, lines 10897-11491: vertical ADS used, bypass, full cycles, non-empty cycles, inserts, NACK, occupancy, and starved events. Variants distinguish `AD_AG0`, `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, and `IV`.
- UPI peer credits and prefetch, lines 11502-11656: peer AD and BL credit-empty events by VN/message class plus VNA, and a single `UNC_M3UPI_UPI_PREFETCH_SPAWN` event.
- Vertical ring in-use, lines 11665-11808: AD, AK, BL, and IV vertical ring in-use events. AD/AK/BL are split into `UP_EVEN`, `UP_ODD`, `DN_EVEN`, and `DN_ODD`; IV has only `UP` and `DN`.
- VN0 credit used, lines 11819-11877: beginning of `UNC_M3UPI_VN0_CREDITS_USED`, with visible `NCB`, `NCS`, `REQ`, `RSP`, `SNP`, and partial `WB` records.

## Control Flow

There is no local runtime control flow in this JSON source. The effective flow is external:

1. The pmu-events build tooling parses the JSON array and converts event objects into perf's generated event tables.
2. At runtime, perf matches a user-selected `EventName` against the generated Skylake-X uncore event table.
3. Perf programs the M3UPI PMU using the record's `EventCode`, `UMask`, valid `Counter` set, package scope, and unit name.
4. User-facing descriptions are surfaced in commands such as `perf list` and in tooling that consumes the generated event metadata.

Within the chunk, the naming pattern is the closest thing to control structure: broad hardware blocks (`RxC`, `RxR`, `TxC`, `TxR`, ring, UPI peer) are expanded into matrix-like variants over virtual network (`VN0`/`VN1`), message class (`REQ`, `RSP`, `SNP`, `WB`, `NCB`, `NCS`), direction (`UP`/`DN`), parity (`EVEN`/`ODD`), agent group, target group, and queue/flit state.

## State

- Hardware state represented by these records includes ring occupancy/use, bounce and sink-starvation cycles, source throttling, arbitration losses, no-credit conditions, bypasses, collisions, queue occupancy, inserts, held messages, packing misses, prefetch activity, VNA/VN0 credit use, peer credit emptiness, and Tx/Rx ring full/non-empty/starved states.
- Logical protocol state is encoded in suffixes:
  - `VN0`, `VN1`, and `VNA` separate virtual networks and shared credit pools.
  - `AD`, `AK`, `BL`, and `IV` identify ring or protocol channels.
  - `REQ`, `RSP`, `SNP`, `WB`, `NCB`, and `NCS` identify message classes.
  - `AG0`, `AG1`, `TGR0`-`TGR5`, `UP`, `DN`, `EVEN`, and `ODD` refine routing or target dimensions.
- All visible events are package-scoped uncore events for `M3UPI`, so the state is not per logical CPU. Counter choice is part of the state contract because most records allow counters `0,1,2`, while the visible horizontal TxR credit-stall target-group records are restricted to counter `0`.

## Dependencies

- Perf's pmu-events JSON parser and generated table format must understand the fields used here: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- Correct behavior depends on Skylake-X M3UPI uncore PMU programming semantics for event codes `0x1C` through `0xD6` visible in this slice, especially where one `EventCode` is reused with many `UMask` values.
- The meaning of abbreviations such as `AD`, `AK`, `BL`, `IV`, `BNC`, `CRD`, `FLQ`, `SMI3`, `VNA`, `VN0`, `VN1`, `D2K`, `P1P`, and `TxQ` is defined by Intel uncore/UPI documentation and by adjacent event descriptions elsewhere in this source file.
- Cross-file consumers in perf decide how `Experimental` affects display and whether `PerPkg` changes aggregation or alias naming. This chunk only supplies metadata.
- The JSON array delimiters and complete neighboring records are outside this range, so syntactic validity depends on source lines before 6274 and after 11877.

## Risks And Edge Cases

- Boundary split: line 6274 starts inside a previous horizontal ring-bounce `AK` object. A chunk-only parser would see trailing fields without `BriefDescription`, `Counter`, `EventCode`, or `EventName`.
- Boundary split: line 11877 stops inside `UNC_M3UPI_VN0_CREDITS_USED.WB`; its `UMask`, `Unit`, and closing object lines are outside the chunk.
- Several visible descriptions appear mismatched to their event-name suffixes. For example, `UNC_M3UPI_VN0_CREDITS_USED.NCB` has brief text saying `WB on BL`, while `UNC_M3UPI_VN0_CREDITS_USED.WB` has brief text saying `RSP on BL`; similar NCB/NCS/WB wording should be checked against adjacent chunks or the original source of the event table.
- Because many families share the same `EventCode` and differ only by `UMask`, duplicate or wrong masks would silently redirect a named event to the wrong hardware subcondition. The repeated matrix patterns make copy/paste mistakes plausible.
- `Counter: "0"` is restricted to the `STALL_NO_TxR_HORZ_CRD_*` family in this range. Tooling or documentation that assumes all M3UPI events can use counters `0,1,2` would mishandle these stall events.
- The `Experimental` marker is pervasive. Users and higher-level tools should treat these aliases as lower-stability metadata than non-experimental perf events.
- Ring direction descriptions in the vertical ring-in-use records explain that `UP`/`DN` map differently depending on left/right side of the ring and CBo position. Consumers that aggregate naively across CBo positions may combine physically different rings.
- Some descriptions omit `PublicDescription` in the ring sink-starvation/source-throttle area, relying only on `BriefDescription`. Documentation generated from `PublicDescription` alone would lose those events' explanations.

## Unresolved Cross-Chunk References

- The complete object for `UNC_M3UPI_RING_BOUNCES_HORZ.AK` begins before line 6274.
- The complete object for `UNC_M3UPI_VN0_CREDITS_USED.WB` continues after line 11877, and the later `VN0_NO_CREDITS` family begins immediately after this chunk.
- Earlier chunks likely contain the start of the `M3UPI` unit and preceding event families such as multi-slot receive events and the missing horizontal ring-bounce `AD`/`AK` records.
- Later chunks are needed to finish VN0 credit events and cover additional credit/no-credit or other M3UPI families after line 11877.
- The perf parser, generated C table representation, and Skylake-X uncore PMU implementation are outside this JSON chunk, so exact runtime validation, counter allocation, and alias-display behavior cannot be proven from this slice alone.
