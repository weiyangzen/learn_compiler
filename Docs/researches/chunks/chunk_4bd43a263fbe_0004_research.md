# Chunk Research: chunk_4bd43a263fbe_0004

Source: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`, lines 16800-17915.

## Scope

This chunk is the final segment of a Linux `perf` PMU event JSON table for Ice Lake Xeon uncore interconnect events. It is declarative metadata, not executable code. Each object describes one event or umask variant that the perf PMU event tooling can expose by `EventName`, `EventCode`, optional `UMask`, `Counter`, `Unit`, and flags such as `PerPkg` and `Experimental`.

The line range starts inside the tail of the preceding `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` object: only its `UMask` and `Unit` fields plus closing brace are visible at lines 16800-16802. The rest of the chunk contains complete event objects and closes the top-level JSON array at line 17915.

## APIs and Data Surface

The effective API is the PMU event-name namespace consumed by perf tooling:

- `UNC_UPI_RxL_BYPASSED.SLOT0` through `.SLOT2` use `EventCode` `0x31`, `Counter` `0,1,2,3`, `Unit` `UPI`, and slot `UMask` values `0x1`, `0x2`, `0x4`. They count receive flits that bypass the RxQ flit buffer.
- `UNC_UPI_RxL_CRC_ERRORS` (`0x0B`) and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` (`0x08`) describe link CRC errors and LLR retry requests.
- `UNC_UPI_RxL_CREDITS_CONSUMED_VN0`, `VN1`, and `VNA` use codes `0x39`, `0x3A`, and `0x38` to count RxQ credit consumption by virtual network.
- `UNC_UPI_RxL_FLITS.*` use `EventCode` `0x03` with masks for received flit classes and slots: `ALL_DATA`, `ALL_NULL`, `DATA`, `IDLE`, `LLCRD`, `LLCTRL`, `NON_DATA`, `NULL`, `PROTHDR`, and `SLOT0` to `SLOT2`.
- `UNC_UPI_RxL_INSERTS.SLOT0` through `.SLOT2` use `EventCode` `0x30` and slot masks for RxQ flit buffer allocations.
- `UNC_UPI_RxL_OCCUPANCY.SLOT0` through `.SLOT2` use `EventCode` `0x32` and slot masks for cycle-accumulated RxQ occupancy.
- `UNC_UPI_RxL_SLOT_BYPASS.*` uses `EventCode` `0x33` and masks for source slot to alternate RxQ routing combinations, but has only terse generated descriptions.
- `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0P_POWER_CYCLES_LL_ENTER`, `UNC_UPI_TxL0P_POWER_CYCLES_M3_EXIT`, and `UNC_UPI_TxL0_POWER_CYCLES` describe UPI transmit-link clock-active and power-state cycles.
- `UNC_UPI_TxL_BASIC_HDR_MATCH.*` uses `EventCode` `0x04` for transmit-side header class matching, mirroring the receive-side family from earlier chunks. Variants include `NCB`, `NCS`, `REQ`, `RSPCNFLT`, `RSPI`, `RSP_DATA`, `RSP_NODATA`, `SNP`, and `WB`, with `_OPC` variants where opcode matching is enabled.
- `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_FLITS.*`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` expose transmit-side buffer bypass, flit class, allocation, and occupancy counters.
- `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01` and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` describe VNA credit-return behavior on the UPI link.
- The chunk then switches from `Unit` `UPI` to `Unit` `UBOX`: `UNC_U_CLOCKTICKS`, `UNC_U_EVENT_MSG.*`, `UNC_U_LOCK_CYCLES`, `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, `UNC_U_M2U_MISC3.*`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, `UNC_U_RACU_DRNG.*`, and `UNC_U_RACU_REQUESTS`.

Most entries are marked `"PerPkg": "1"`, meaning the event is package scoped. Most detailed UPI and UBOX events in this range are also marked `"Experimental": "1"`, while rollup flit events such as `ALL_DATA`, `ALL_NULL`, `NON_DATA`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0_POWER_CYCLES`, and `UNC_U_CLOCKTICKS` are not uniformly experimental.

## Control Flow

There is no runtime control flow in this file. Perf's generated event tables or JSON reader will process the top-level array sequentially and register each object as an event definition. The ordering is still meaningful for maintainers: the chunk groups UPI receive events first, then UPI transmit/power events, then UBOX events, ending the file.

Where a family shares an `EventCode`, the control behavior is deferred to PMU encoding: users select an event name, and perf programs the shared event code plus the variant `UMask`. Examples include `UNC_UPI_RxL_FLITS.*` (`0x03`), `UNC_UPI_TxL_FLITS.*` (`0x02`), and `UNC_U_EVENT_MSG.*` (`0x42`).

## State and Semantics

The state represented here is hardware counter selection state:

- `Counter` constrains which programmable counters may count the event. UPI events in this chunk generally allow counters `0,1,2,3`; UBOX events generally allow `0,1`; `UNC_U_CLOCKTICKS` uses the dedicated `FIXED` counter.
- `EventCode` and `UMask` encode the hardware selector. Missing `UMask` indicates the event uses only its base event code or has no listed mask in this JSON.
- `Unit` selects the uncore PMU block (`UPI` or `UBOX`) that owns the event.
- `PerPkg` indicates package-level aggregation.
- `Experimental` signals events whose interface or interpretation may be less stable.

The public descriptions describe hardware queues and link-layer state rather than software state. Several events are intended to be used together for derived metrics: RxQ inserts with RxQ occupancy to estimate lifetime, RxQ occupancy with not-empty cycles to estimate average occupancy, and Tx inserts/occupancy with cycles-not-empty or allocation counts for TxQ residency.

## Dependencies

This chunk depends on the surrounding JSON array structure and on perf's pmu-events schema accepting the fields used here. It also depends on architectural definitions for Ice Lake Xeon UPI and UBOX PMU encodings: event codes, umask meanings, counter availability, package scope, and names such as L0, L0p, L0c, LLR, LLCRD, LLCTRL, VN0/VN1/VNA, BGF, RxQ, TxQ, IDI, RACU, and M2U.

The `UNC_UPI_TxL_BASIC_HDR_MATCH.*` and visible tail of `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` depend on the bitfield convention described in their `PublicDescription`: message class, message class enable, opcode, opcode enable, local/remote enables, data and non-data header enables, dual-slot header enable, and single-slot header enable. The actual bit layout is not defined structurally in this chunk beyond encoded `UMask` values.

## Risks and Edge Cases

- The requested range starts mid-object, so any per-chunk tooling that treats this line slice as standalone JSON will fail. The full file remains a single valid array ending at line 17915.
- Several events have only machine-style `BriefDescription` values and no `PublicDescription`, especially `UNC_UPI_RxL_SLOT_BYPASS.*`, `UNC_UPI_TxL0P_CLK_ACTIVE.*`, many `UNC_U_M2U_MISC*` events, and `UNC_U_RACU_DRNG.*`. Consumers can expose names and encodings, but user-facing documentation is sparse.
- The `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` description says the Rx side receives `LLC_REQ_ACK` and avoids more `LLR_REQ_NACKs`; this may be a typo or terminology mismatch with LLR. Cross-check against vendor documentation before relying on exact wording.
- The `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` description contains a spelling error, `waitng`, which is harmless for parsing but visible in generated perf descriptions.
- Flit mask semantics are compositional. For `DATA`, the description says a data flit consumes all slots but count contribution depends on selected slot masks, so derived calculations can be wrong if users assume every data flit increments by exactly one.
- Some aggregate masks overlap with individual masks, for example `ALL_DATA`, `ALL_NULL`, `NON_DATA`, and slot masks in the flit families. They should be treated as alternative event encodings, not independent mutually exclusive state variables.
- UPI power-state events are per link and per direction. Comparing Tx-side state events with Rx-side activity from earlier chunks can be misleading unless link direction is accounted for.

## Unresolved Cross-Chunk References

- The first visible lines complete `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC`, whose `BriefDescription`, `EventName`, `EventCode`, and `PublicDescription` begin before line 16800.
- The receive-side header-match family that precedes this chunk is needed to compare `EventCode` `0x05` receive matches with the transmit-side `EventCode` `0x04` matches listed here.
- Some descriptions refer to related events not visible in this chunk, such as Flit Buffer Not Empty or cycles-not-empty events used for average occupancy calculations.
- UPI receive/transmit symmetry spans chunks: this chunk contains most Rx flit/buffer details and Tx flit/buffer details, but earlier chunks likely define additional Rx link power, Rx header-match, and possibly common interconnect events needed for a complete per-file map.
