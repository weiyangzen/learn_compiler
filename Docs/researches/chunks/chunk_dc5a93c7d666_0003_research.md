# Chunk Research: chunk_dc5a93c7d666_0003

Source: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 11955-13859

## Scope

This chunk is a data-only JSON section from the Cascade Lake X uncore interconnect PMU event table used by Linux `perf`. It contains event descriptor objects for Intel uncore units, not executable code. Each object maps a public event name to the low-level PMU selector fields that perf's pmu-events generation and runtime event lookup code can consume.

The line range starts inside the final fields of `UNC_M3UPI_VN0_CREDITS_USED.NCS` and then continues with complete event entries through the end of the JSON array. Visible event groups include:

- M3UPI virtual-network credit usage and no-credit counters for VN0 and VN1 message classes.
- One deprecated `UNC_NoUnit_TxC_BL.DRS_UPI` alias in the `M2M` unit.
- UPI link-level clocks, direct attempts, VNA flow queue credit state, M3 bypass/RxQ blocking, M3 credit return blocking, slot-2 request source, link power-state cycles, RxL and TxL header-match events, RxL and TxL FLIT events, buffer bypass/insert/occupancy events, and VNA credit-return events.
- Deprecated UPI aliases for old direct-attempt names, `*_FLITS.NULL`, `*_FLITS.PROT_HDR`, and legacy `*_HDR_MATCH.*` names.
- Final UBOX events for UBOX fixed clockticks, uncore message reception, lock/split-lock cycles, PHOLD cycles, RACU DRNG activity, and RACU requests.

## APIs

The API surface is the JSON schema expected by the Linux perf PMU event pipeline. The chunk exposes event descriptor fields rather than C functions:

- `EventName` is the user-facing perf event name, such as `UNC_UPI_RxL_FLITS.ALL_DATA` or `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode` provides the base hardware event selector.
- `UMask`, when present, selects a sub-event, message class, slot, opcode match mode, or condition bit.
- `Unit` names the uncore PMU block: `M3UPI`, `M2M`, `UPI`, or `UBOX`.
- `Counter` constrains supported counters: most M3UPI events use `0,1,2`, most UPI/M2M events use `0,1,2,3`, UBOX programmable events use `0,1`, and `UNC_U_CLOCKTICKS` uses `FIXED`.
- `PerPkg` marks events as package-scoped.
- `Experimental` marks many lower-level diagnostic events as less stable or less public.
- `Deprecated` marks old event names retained as compatibility aliases and often points users to a replacement in `BriefDescription`.
- `BriefDescription` and `PublicDescription` document perf-facing descriptions. Some experimental events have only terse names or brief descriptions.

Important event families and selector patterns visible in the chunk:

- `UNC_M3UPI_VN0_CREDITS_USED.*` uses event code `0x5C`; `UNC_M3UPI_VN1_CREDITS_USED.*` uses `0x5D`; `UNC_M3UPI_VN0_NO_CREDITS.*` uses `0x5E`; `UNC_M3UPI_VN1_NO_CREDITS.*` uses `0x5F`. Their masks identify message classes such as `REQ` (`0x1`), `SNP` (`0x2`), `RSP` (`0x4`), `WB` (`0x8`), `NCB` (`0x10`), and `NCS` (`0x20`).
- `UNC_UPI_DIRECT_ATTEMPTS.*` uses event code `0x12`; deprecated `D2K` and current `D2U` share mask `0x2`.
- `UNC_UPI_FLOWQ_NO_VNA_CRD.*` uses event code `0x18` with masks for AD, AK, and BL VNA credit-depth thresholds.
- `UNC_UPI_M3_BYP_BLOCKED.*`, `UNC_UPI_M3_RXQ_BLOCKED.*`, and `UNC_UPI_M3_CRD_RETURN_BLOCKED` describe M3 path backpressure or credit-return issues.
- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` uses event code `0x5`; `UNC_UPI_TxL_BASIC_HDR_MATCH.*` uses event code `0x4`. Both families expose message-class matching and `_OPC` variants where opcode fields are encoded through the mask.
- `UNC_UPI_RxL_FLITS.*` uses event code `0x3`; `UNC_UPI_TxL_FLITS.*` uses event code `0x2`. Their masks combine slot-selection bits with data, null, idle, LLCRD, LLCTRL, and protocol-header classifications.
- `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, and `UNC_UPI_RxL_BYPASSED.*` use slot masks for receive-side buffer activity. `UNC_UPI_TxL_INSERTS`, `UNC_UPI_TxL_OCCUPANCY`, and `UNC_UPI_TxL_BYPASSED` are transmit-side aggregate events.
- `UNC_U_EVENT_MSG.*` uses UBOX event code `0x42` with masks for VLW, MSI, IPI, doorbell, and interrupt-priority message categories.

## Control Flow

There is no runtime control flow in this chunk. The effective ordering is declarative and grouped by unit and event family:

1. Finish the visible tail of an M3UPI VN0 credit-used event and then define remaining VN0/VN1 credit-used and no-credit variants.
2. Carry a deprecated no-unit/M2M alias that redirects users to a newer M2M transmit-credit event outside this line range.
3. Define UPI base clocks, direct routing attempts, flow-queue credit conditions, M3 bypass/RxQ blocking, power-management state counters, and request source classification.
4. Define receive-link UPI events before transmit-link UPI events: basic header matching, FLIT classification, buffer insert/occupancy/bypass, and deprecated compatibility aliases.
5. End with UPI transmit queue and VNA credit-return events.
6. Close the file with UBOX clock, message, lock, PHOLD, DRNG, and RACU request events.

Consumer code will parse this JSON as event metadata and translate a requested `EventName` into unit, event code, mask, counter restrictions, and descriptive metadata. This chunk itself does not perform lookup, validation, scheduling, or counter programming.

## State

The chunk describes hardware state that can be counted by uncore PMU counters, but it stores no software state. State categories represented by the event metadata include:

- Credit allocation state: VN0/VN1 credit use and no-credit cycles in M3UPI, VNA credit availability in UPI flow queues, consumed receive credits for VN0/VN1/VNA, and VNA credit returns pending or blocked.
- Link traffic state: UPI receive/transmit FLIT classes, protocol headers, null/idle FLITs, LLCRD/LLCTRL traffic, data/non-data traffic, and per-slot activity.
- Routing and bypass state: direct data-response attempts, M3 bypass blockage reasons, RxQ blockage reasons, slot bypass paths, receive-buffer bypass, and transmit-buffer bypass.
- Queue state: receive-link inserts and occupancy by slot, transmit flit-buffer allocations, transmit occupancy, and derived lifetime/occupancy measurements described in public text.
- Link power state: L1, L0, L0p, PHY init cycles, L1 request/nack events, and TxL0p active clock-source subconditions.
- Header classification state: receive and transmit basic-header matches for NCB, NCS, REQ, SNP, response data/no-data, conflict/invalid responses, writeback, and opcode-filtered variants.
- UBOX package state: UBOX fixed clockticks, received interrupt/message classes, IDI lock/split-lock starts, PHOLD assert-to-ack cycles, DRNG-related RACU activity, and outstanding RACU register requests.

Most state is package-scoped through `PerPkg: "1"`. Counter width, overflow behavior, multiplexing, and unit instance enumeration are not described here; those are supplied by perf's uncore PMU implementation and generated event tables.

## Dependencies

This chunk depends on the surrounding perf PMU event infrastructure and adjacent data:

- The JSON array and object boundary context begins before line 11955. The first visible fields are only the `UMask` and `Unit` tail of a preceding M3UPI event.
- The file is consumed by Linux `tools/perf/pmu-events` tooling, which validates the JSON schema and generates compact event tables for perf. The chunk assumes those tools understand string-valued numeric fields such as `EventCode`, `UMask`, `Counter`, `PerPkg`, `Experimental`, and `Deprecated`.
- Event semantics depend on Intel Cascade Lake X uncore PMU definitions. The file records selector encodings and descriptions, but hardware-specific details such as exact counter width, unit instance mapping, edge/threshold behavior, and any errata are outside the chunk.
- Deprecated aliases depend on replacement events elsewhere in this file or related Cascade Lake X event files, including `UNC_M2M_TxC_BL.DRS_UPI`, `UNC_UPI_DIRECT_ATTEMPTS.D2U`, `UNC_UPI_*_BASIC_HDR_MATCH.*`, and `UNC_UPI_*_FLITS.PROTHDR`/`ALL_NULL`.
- UPI receive and transmit families intentionally mirror each other with different event codes. Tooling or documentation that summarizes them should preserve the Rx/Tx event-code distinction instead of merging by suffix alone.

## Risks

- The line range begins inside an object, so any chunk-local parser would fail unless it reconstructs context from the previous lines. Research or merge code must treat line 11955 as a partial boundary, not a standalone JSON object start.
- Deprecated event names share selector encodings with replacements in several cases. A merged report should distinguish compatibility aliases from preferred public names to avoid double-counting the apparent API surface.
- Some descriptions appear inconsistent or terse. For example, some M3UPI `BriefDescription` suffixes mention WB/NCB/RSP in ways that do not perfectly align with their event-name suffixes, and many experimental UPI events use only the event name as the brief description.
- Several masks encode compound match behavior, especially `_OPC` header-match masks such as `0x108`, `0x10a`, `0x10c`, `0x10d`, `0x10e`, `0x10f`, `0x12a`, and `0x1aa`. Consumers must preserve these as hardware encodings rather than interpreting them as simple independent bit flags.
- FLIT event masks combine slot and type dimensions. For example, aggregate masks such as `ALL_DATA`, `ALL_NULL`, and `NON_DATA` are not simple aliases for a single class bit; downstream explanations should avoid reducing them to one slot or one packet class.
- Experimental markers dominate many diagnostic events. User-facing tooling may hide, warn on, or treat these differently depending on perf policy.
- Per-package uncore events may behave differently from per-core PMU events with respect to aggregation and socket topology. Any higher-level metric must account for package scope and UPI link instances.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_VN0_CREDITS_USED.NCS` starts before line 11955. This chunk sees only its `UMask: "0x20"` and `Unit: "M3UPI"` tail; its name, event code, counter list, descriptions, and flags are in the previous chunk.
- The M3UPI VN0 credit-used family also includes `UNC_M3UPI_VN0_CREDITS_USED.NCB` before this chunk. The visible VN0 credit-used set is incomplete unless adjacent chunk data is included.
- The deprecated `UNC_NoUnit_TxC_BL.DRS_UPI` entry points to `UNC_M2M_TxC_BL.DRS_UPI`, which is not visible in this range.
- Deprecated UPI receive/transmit header-match entries point to `UNC_UPI_RxL_BASIC_HDR_MATCH.*` or `UNC_UPI_TxL_BASIC_HDR_MATCH.*` replacements. Most replacements are visible in this chunk, but the full deprecation policy and any older names outside the visible suffix set require whole-file context.
- Deprecated `UNC_UPI_RxL_FLITS.NULL`, `UNC_UPI_TxL_FLITS.NULL`, `UNC_UPI_RxL_FLITS.PROT_HDR`, and `UNC_UPI_TxL_FLITS.PROT_HDR` point to replacement `ALL_NULL` or `PROTHDR` names visible nearby, but any consumer compatibility handling is implemented outside this JSON.
- This chunk ends at the file's closing `]`, so there is no next-chunk continuation. Whole-file analysis still needs earlier chunks for the file opening array, prior units, and the complete event-family context leading into M3UPI line 11955.
