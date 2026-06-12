# Chunk Research: chunk_bfb9164fbb7b_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`
Line range: 11878-13758

## Scope

This chunk is the final data-only slice of the Skylake X uncore interconnect PMU event JSON file. It contains JSON event objects consumed by perf's pmu-events generation pipeline; it has no executable code, functions, classes, local variables, or runtime branches.

The requested range starts at line 11878 inside the tail of an existing `UNC_M3UPI_VN0_CREDITS_USED.WB` object from the previous chunk. It then covers complete event objects for the end of `M3UPI`, one deprecated `M2M` alias, most of the `UPI` event catalog, and the final `UBOX` event objects. The range ends at line 13758 with the closing `]` of the JSON array, so this chunk includes the file trailer but not the file opening.

## APIs And Data Defined

The API surface is a set of perf PMU event descriptors. Each event object maps a user-visible event name to hardware event-select fields and metadata:

- `EventName`: the perf event mnemonic, for example `UNC_UPI_RxL_FLITS.ALL_DATA`.
- `EventCode`: the event select value programmed by the uncore PMU driver.
- `UMask`: the unit mask when the event has subselectors.
- `Unit`: the uncore PMU unit name, mainly `M3UPI`, `UPI`, and `UBOX` in this chunk, plus one `M2M` compatibility entry.
- `Counter`: the valid counter set, usually `0,1,2,3` for `UPI`, `0,1,2` for `M3UPI`, `0,1` for `UBOX`, and `FIXED` for `UNC_U_CLOCKTICKS`.
- `PerPkg`: all visible complete events are package-scoped.
- `Experimental` and `Deprecated`: optional flags that affect stability expectations and replacement guidance.
- `BriefDescription` and `PublicDescription`: text used for event help and generated tables.

Visible event families:

- `UNC_M3UPI_VN0_NO_CREDITS.*`, `UNC_M3UPI_VN1_CREDITS_USED.*`, and `UNC_M3UPI_VN1_NO_CREDITS.*` count M3-to-UPI virtual-network credit usage or no-credit cycles by message class: `REQ`, `SNP`, `RSP`, `WB`, `NCB`, and `NCS`.
- `UNC_NoUnit_TxC_BL.DRS_UPI` is a deprecated `M2M` event that points users to `UNC_M2M_TxC_BL.DRS_UPI`.
- `UNC_UPI_CLOCKTICKS`, direct-attempt events, flow-queue credit events, M3 bypass/RxQ blocked events, PHY and L1/L0/L0p power-state events, and slot-2 request-source events describe link clocks, link power, and internal UPI queue pressure.
- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` and `UNC_UPI_TxL_BASIC_HDR_MATCH.*` describe receive/transmit path basic-header matching by message class and opcode-select variants.
- `UNC_UPI_RxL_FLITS.*` and `UNC_UPI_TxL_FLITS.*` describe received/transmitted FLIT classes, slots, data, protocol header, LLCRD, LLCTRL, idle, null, and non-data categories.
- `UNC_UPI_RxL_BYPASSED.*`, `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, and `UNC_UPI_RxL_SLOT_BYPASS.*` describe Rx queue bypass, allocation, occupancy, and slot-to-RxQ bypass routing.
- `UNC_UPI_RxL_CRC_ERRORS` and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` cover CRC and link-layer retry request behavior.
- `UNC_UPI_RxL_CREDITS_CONSUMED_VNA/VN0/VN1`, `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01`, and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` expose UPI credit consumption and return state.
- Deprecated `UNC_UPI_RxL_HDR_MATCH.*`, `UNC_UPI_TxL_HDR_MATCH.*`, `UNC_UPI_RxL_FLITS.NULL`, `UNC_UPI_RxL_FLITS.PROT_HDR`, `UNC_UPI_TxL_FLITS.NULL`, and `UNC_UPI_TxL_FLITS.PROT_HDR` remain as compatibility aliases or obsolete names with replacement hints where available.
- `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` describe transmit queue bypass, allocation, and occupancy.
- `UNC_U_CLOCKTICKS`, `UNC_U_EVENT_MSG.*`, `UNC_U_LOCK_CYCLES`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, `UNC_U_RACU_DRNG.*`, and `UNC_U_RACU_REQUESTS` describe UBOX fixed clock ticks, event messages, lock/split-lock cycles, PHOLD cycles, DRNG requests, and RACU requests.

## Control Flow

There is no direct control flow in this chunk. The logical data ordering is:

1. Finish an M3UPI VN0 credits-used object started before the line range.
2. Emit M3UPI VN0 no-credit and VN1 credit/no-credit event variants.
3. Preserve one deprecated no-unit `M2M` alias.
4. Emit UPI link, power, queue, receive, transmit, FLIT, header-match, CRC, credit, and occupancy events.
5. Emit the final UBOX event descriptors and close the JSON array.

Runtime control flow is external. During a perf build, `tools/perf/pmu-events/jevents.py` reads JSON event files under `tools/perf/pmu-events/arch`, validates/parses the objects, and generates `pmu-events.c` tables. At perf runtime, event lookup code uses the generated tables to expose names, descriptions, event codes, unit masks, units, counter constraints, and deprecation metadata to users and to uncore PMU event setup.

## State And Data Effects

This chunk mutates no software or hardware state by itself. It is declarative metadata.

The represented state is Skylake X uncore hardware event selection. When consumed by perf, entries can affect which uncore PMU event code and unit mask are programmed for a named event. The `PerPkg` flag identifies package-scope counting, `Counter` constrains which counters are valid, and `Unit` routes the event to the relevant uncore PMU instance namespace.

Several entries are diagnostic counters for internal link state rather than normal traffic counters. Examples include L0/L0p/L1 power-state cycles, PHY init cycles, flow-queue credit starvation, M3 bypass or RxQ blocks, CRC errors, link-layer retry requests, VNA credit return occupancy, and Rx/Tx queue occupancy. Many entries have `Experimental: "1"`, signaling weaker stability or support guarantees than ordinary public events.

## Dependencies

- The file is part of the x86 Skylake X pmu-events model selected through `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`, where Skylake X model identifiers map to the `skylakex` directory.
- `sources/linux/tools/perf/pmu-events/Build` invokes `pmu-events/jevents.py` to generate C event tables from JSON files, unless perf is built with generated events disabled.
- The generated event table schema depends on standard pmu-events JSON keys such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `PerPkg`, `BriefDescription`, `PublicDescription`, `Experimental`, and `Deprecated`.
- Runtime interpretation depends on perf uncore PMU support for Skylake X units named here, especially `M3UPI`, `UPI`, `UBOX`, and the deprecated `M2M` alias entry.
- Hardware semantics for UPI message classes, virtual-network credits, FLIT slots, link states, CRC/LLR behavior, and UBOX RACU/DRNG events are defined outside this JSON file.

## Risks And Invariants

- JSON validity is a hard invariant. This chunk starts mid-object but ends with the file-level closing array bracket; merged with previous chunks it must remain a valid array of objects.
- Event names are user-facing APIs. Renaming or removing non-deprecated names can break scripts and documentation that invoke perf events by mnemonic.
- `Deprecated: "1"` objects intentionally remain present. Consumers should prefer the replacement events named in `BriefDescription`, but deleting aliases may break compatibility.
- `EventCode` plus `UMask` pairings are the core hardware contract. A wrong value can silently count a different hardware condition while still parsing and building successfully.
- Counter constraints differ by unit: M3UPI uses `0,1,2`, UPI uses `0,1,2,3`, UBOX mostly uses `0,1`, and `UNC_U_CLOCKTICKS` uses `FIXED`. Treating them as interchangeable can produce invalid event scheduling.
- Many `UPI_*_BASIC_HDR_MATCH.*_OPC` masks rely on opcode selection encoded in `UMask[7:4]` per the descriptions. This JSON lists base event variants but does not show how a user supplies or composes custom opcode filters.
- Several descriptions contain visible spelling or terminology inconsistencies, such as QPI wording in VN1 descriptions, `Ulra`, `coutns`, `waitng`, and `bypasssed`. These are documentation quality risks rather than parser risks.
- `UNC_UPI_RxL_HDR_MATCH.WB` has deprecated `UMask` `0xb`, while its replacement `UNC_UPI_RxL_BASIC_HDR_MATCH.WB` uses `0xd`; compatibility behavior should be checked before assuming a simple alias.
- The first visible line is only `UMask`/`Unit` for an object whose identifying fields are before the range. Any chunk merge must preserve that boundary context.

## Unresolved Cross-Chunk References

- Lines before 11878 contain the start of the `UNC_M3UPI_VN0_CREDITS_USED.WB` object whose final `UMask` and `Unit` fields appear at this chunk boundary.
- Earlier chunks contain the file opening bracket, any model-level context implied by preceding event families, and most M3UPI event families before VN0/VN1 credit/no-credit completion.
- Replacement target `UNC_M2M_TxC_BL.DRS_UPI` is not defined in this requested range; it may appear earlier in this file or another Skylake X uncore PMU JSON file.
- The `UNC_UPI_*_BASIC_HDR_MATCH.*_OPC` entries reference opcode selection in `UMask[7:4]`, but this chunk does not include a table of opcode values or an example composition syntax.
- Runtime users of these entries, generated `pmu-events.c`, uncore PMU driver code, and any tests that validate event names or aliases are outside this chunk.
