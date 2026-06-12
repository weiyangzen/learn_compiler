# Chunk Research: chunk_950ca266533c_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`  
Line range: 6510-7626

## Scope

This chunk is the second and final slice of Sapphire Rapids `uncore-interconnect.json`, a static perf PMU event table consumed by `tools/perf/pmu-events/jevents.py`. It contains JSON object fields for UPI link-layer receive/transmit events, UPI link power and credit events, and the final UBOX message/M2U/RACU events before the file-closing `]`.

The range starts in the middle of the first visible event object, `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`: its `BriefDescription`, `Counter`, and `EventCode` are at lines 6506-6509 in the previous chunk. From line 6510 onward this slice contains 108 visible `EventName` entries, ending with `UNC_U_RACU_REQUESTS` and the JSON array terminator. The full file parses as 728 event objects.

## APIs And Data Surface

The public surface is data, not executable code. Each object describes a perf event candidate with fields such as:

- `EventName`: the symbolic event name shown to users and embedded into generated PMU event tables.
- `EventCode` and optional `UMask`: the low-level selector values that `jevents.py` converts into perf event encodings such as `event=` and `umask=`.
- `Unit`: maps these entries to uncore PMU families. This chunk uses `UPI` for Ultra Path Interconnect link events and `UBOX` for uncore box events.
- `Counter`: declares allowed counter indexes, mostly `0,1,2,3` for UPI and narrower `0` or `0,1` for UBOX families.
- `BriefDescription` and optional `PublicDescription`: user-facing text surfaced by `perf list` and JSON output modes.
- `Experimental`, `PerPkg`, and occasional `FCMask`/`PortMask`: metadata flags used by perf tooling and generated tables.

Visible UPI families include:

- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` and `UNC_UPI_TxL_BASIC_HDR_MATCH.*` for receive/transmit protocol header matching over non-coherent bypass or standard message classes, with opcode-match variants.
- `UNC_UPI_RxL_FLITS.*`, `UNC_UPI_RxL_ANY_FLITS.*` continuation, `UNC_UPI_TxL_FLITS.*`, and `UNC_UPI_TxL_ANY_FLITS.*` for slot, data, non-data, null, LLCRD, LLCTRL, protocol-header, and aggregate flit counting.
- `UNC_UPI_RxL_BYPASSED.*`, `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, `UNC_UPI_RxL_SLOT_BYPASS.*`, `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` for RxQ/TxQ bypass, allocation, occupancy, and slot-routing behavior.
- `UNC_UPI_RxL_CRC_ERRORS`, `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT`, `UNC_UPI_RxL_CREDITS_CONSUMED_*`, and `UNC_UPI_VNA_CREDIT_RETURN_*` for link retry/error and virtual-network credit accounting.
- `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES*`, and `UNC_UPI_TxL0_POWER_CYCLES` for transmit-direction L0/L0p clock and power-state residency/transition events.

Visible UBOX families include:

- `UNC_U_EVENT_MSG.*` for received doorbell, interrupt, IPI, MSI, and virtual logical wire messages.
- `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, and `UNC_U_M2U_MISC3.*` for M2U receive/transmit channel occupancy or credit-overflow cycle events across CBO/UPI, NCB/NCS, VN0, BL, AK, and AKC categories.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK` for PHOLD assert-to-ack timing.
- `UNC_U_RACU_DRNG.*` and `UNC_U_RACU_REQUESTS` for random-number unit activity and outstanding RACU register requests.

## Control Flow

There is no runtime control flow in this JSON chunk. The effective build-time and runtime flow is:

1. The perf build reads architecture PMU JSON files under `tools/perf/pmu-events/arch/x86/sapphirerapids/`.
2. `jevents.py` parses each object, normalizes fields such as `Unit`, `EventCode`, `UMask`, descriptions, and metadata, then emits generated C event tables.
3. Perf runtime lookup uses those generated tables for `perf list`, event aliases, and event encoding when a user requests Sapphire Rapids uncore UPI or UBOX events.

The order in the chunk is catalogue order by hardware block and family: Rx UPI link-layer events, Tx UPI link-layer and power events, VNA credit return events, then UBOX message/M2U/PHOLD/RACU tail events.

## State And Invariants

- The chunk defines static PMU metadata only; it has no mutable variables, functions, branches, or direct hardware accesses.
- Every event object is part of one top-level JSON array. The final `]` at line 7626 closes the whole file, so trailing-comma and bracket correctness matters for every earlier chunk too.
- `EventName` values are stable API strings for perf users and tests. Renaming or removing them changes user-visible event aliases.
- `EventCode`, `UMask`, and `Counter` encode hardware ABI details. The many related events are not duplicates: suffixes such as `SLOT0`, `SLOT1`, `SLOT2`, `DATA`, `NULL`, `PROTHDR`, `NCB`, `NCS`, and `_OPC` select distinct slot masks, protocol classes, or match controls.
- Most visible events are marked `Experimental: "1"` and `PerPkg: "1"`, which means downstream tooling should preserve those flags rather than infer production/stability status from naming alone.
- Some events intentionally omit `UMask` or `PublicDescription`; perf's parser must tolerate optional fields. This is visible for aggregate events such as CRC, Tx buffer, VNA credit, and RACU request counters.
- `FCMask` and `PortMask` appear on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` with zero values. These keys are part of the perf event schema even though most neighboring entries do not use them.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary consumer that parses this JSON and turns entries into generated `pmu-events.c` tables.
- `sources/linux/tools/perf/pmu-events/Build` wires the JSON generation/parsing path into the perf build and includes generated Intel metric/event files.
- `sources/linux/tools/perf/builtin-list.c`, `tools/perf/util/pmu.c`, and related PMU event-table code consume generated descriptions, units, and encodings for `perf list` and event selection.
- Other JSON files in the same Sapphire Rapids directory provide separate PMU event categories and metrics. This chunk only covers the tail of uncore interconnect events and does not define derived metrics.
- Correct interpretation depends on Sapphire Rapids uncore UPI and UBOX hardware documentation for counter semantics, allowed counter indexes, slot encodings, opcode/message-class match bits, and link power-state behavior.

## Risks

- Manual edits can silently generate wrong perf aliases or hardware encodings. JSON validation may pass even if an `EventCode`, `UMask`, `Counter`, or `Unit` is semantically wrong.
- The chunk begins mid-object, so validating `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` requires the previous chunk for its `BriefDescription`, `Counter`, and `EventCode`.
- Description text contains hardware-specific caveats such as opcode matching requiring message-class enablement, slot masks determining how many flit slots count, LLCRD only applying to slot 2, L0p/L0 latency/bandwidth tradeoffs, and link power states being per link and direction. Shortening these strings can remove important measurement constraints.
- Similar Rx and Tx families use different event codes and sometimes different aggregate names. Copy/paste changes across `RxL` and `TxL` can be hard to catch by schema tests alone.
- Several visible descriptions appear terse or vendor-generated, and a few contain spelling or wording issues such as `waitng` and `ProtDDR`. Treat these as source metadata unless there is an upstream correction, because downstream tests may compare generated strings.
- Optional-field sparsity is intentional. Tools that assume every event has `UMask`, `PublicDescription`, `FCMask`, or `PortMask` would mishandle valid entries in this range.
- UBOX events use fewer counters than UPI events; broad transformations that normalize all `Counter` values to `0,1,2,3` would over-advertise unsupported counters.

## Unresolved Cross-Chunk References

- Lines 1-6509 contain the array start, all earlier IRP/M2M/M3UPI/MDF/UPI events, and the first visible event object's opening fields. The final per-file report must merge those families with this tail chunk.
- The previous chunk is needed to complete the `UNC_UPI_RxL_ANY_FLITS.*` family immediately preceding line 6510 and to provide context for the transition into `UNC_UPI_RxL_BASIC_HDR_MATCH.*`.
- Runtime support for generated tables, PMU unit naming, event lookup, and optional-field handling lives outside this JSON file in perf's `jevents.py`, generated C output, PMU lookup code, and tests.
- Hardware-level meaning for opcode/message-class bits, slot masks, virtual-network credits, L0/L0p transitions, PHOLD, M2U channels, RACU, and DRNG activity is not fully specified by this chunk.
