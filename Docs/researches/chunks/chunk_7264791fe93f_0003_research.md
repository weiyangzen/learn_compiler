# Chunk Research: chunk_7264791fe93f_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: `11746-16799`

## Scope

This chunk is a JSON data slice from the Ice Lake Xeon uncore interconnect PMU event table used by Linux `perf` PMU event tooling. It is not executable code; its "APIs" are the event records and fields consumed by perf's pmu-events parser and exposed to users as symbolic event names.

The requested range starts and ends inside event objects:

- Lines 11746-11748 are the tail of `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP`, whose `BriefDescription`, `Counter`, `EventCode`, `EventName`, and `PublicDescription` begin before this chunk.
- Lines 16793-16799 begin `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC`; its `UMask`, `Unit`, and closing brace continue after this chunk at lines 16800-16802.

## API Surface

Each visible record follows the perf PMU event schema:

- `EventName`: symbolic perf event name, usually a base event plus a dot-qualified filter such as `.AD_SNP`, `.VN0_REQ`, `.TGR7`, or `.WB_OPC`.
- `EventCode`: hardware event select value, often shared by a family while `UMask` distinguishes subevents.
- `UMask`: unit mask selecting message class, slot, direction, credit type, virtual network, or traffic class. Some single events omit `UMask`.
- `Counter`: generally `"0,1,2,3"` for most `M3UPI` and `UPI` events; a few RxC packing events use `"0,1,2"`.
- `Unit`: mostly `M3UPI`, switching to `UPI` at `UNC_UPI_CLOCKTICKS` around line 16293.
- `PerPkg`: `"1"` marks package-scoped counting.
- `Experimental`: `"1"` marks all visible records as experimental.
- `BriefDescription` and optional `PublicDescription`: user-facing metadata shown by perf tooling.

Major visible event families:

- `UNC_M3UPI_RxC_*`: VN1 occupancy, VN0/VN1 packing misses, remote VNA credit levels, and VNA credit allocation choices.
- `UNC_M3UPI_RxR_*`: transgress ingress busy/credit starvation, bypass, inserts, and occupancy over AD/BL/AK/AKC/IV filters.
- `UNC_M3UPI_STALL*_NO_TxR_HORZ_CRD_*`: horizontal transgress credit stalls for AD/BL, agent 0/1, and transgress ids.
- `UNC_M3UPI_TxC_*`: CMS transmit-side AD/BL arbitration failures, flit queue bypass, non-empty cycles, inserts, occupancy, and BL writeback queue occupancy.
- `UNC_M3UPI_TxR_HORZ_*` and `UNC_M3UPI_TxR_VERT_*`: ring ADS usage, bypass, full/non-empty cycles, inserts, NACKs, occupancy, and starvation for horizontal and vertical rings.
- `UNC_M3UPI_UPI_PEER_*`: peer AD/BL credit-empty conditions by VN and message type.
- `UNC_M3UPI_VERT_RING_*`: vertical ring in-use state for AD, AK, AKC, BL, IV, and TGC, split by up/down and even/odd where applicable.
- `UNC_M3UPI_VN{0,1}_CREDITS_USED` and `UNC_M3UPI_VN{0,1}_NO_CREDITS`: VN credit consumption and no-credit cycles across REQ/RSP/SNP/WB/NCB/NCS-style filters.
- `UNC_M3UPI_WB_OCC_COMPARE` and `UNC_M3UPI_WB_PENDING`: writeback occupancy comparison and pending-state filters for local destination, route-through, combined local/route-through, and waiting-for-pull states.
- `UNC_M3UPI_XPT_PFTCH`: prefetch arrival, arbitration, bypass, flitting, and loss reasons.
- `UNC_UPI_*`: UPI link clock ticks, direct attempts, flow queue VNA credit states, L0/L0p/L1/power/init cycles, M3 bypass/RxQ block reasons, M3 credit return block, request slot2 classes, and Rx link basic header match filters.

## Control Flow

There is no procedural control flow in this chunk. Runtime behavior is data-driven:

1. Linux perf's PMU event build/generation path reads this JSON table.
2. The table entries become named event aliases for the Ice Lake Xeon uncore interconnect PMUs.
3. At measurement time, `EventCode` and `UMask` are programmed into the appropriate uncore PMU unit (`M3UPI` or `UPI`).
4. Users choose filters through `EventName` aliases rather than constructing raw event select and mask values manually.

Within each family, the control relationship is encoded structurally: a shared `EventCode` provides the base counter source and per-entry `UMask` selects a subcondition. For example, `UNC_UPI_RxL_BASIC_HDR_MATCH.*` uses `EventCode` `0x05` and masks to choose message class/opcode matching variants.

## State And Semantics

The chunk describes hardware-observed state rather than software state:

- Queue state: occupancy, non-empty cycles, inserts, bypasses, full cycles, no-credit stalls, and packing misses.
- Credit state: remote VNA levels, VNA allocation constraints, VN0/VN1 credit use, peer AD/BL credit-empty states, and credit return blocking.
- Ring state: horizontal and vertical ring occupancy, ADS usage, starvation, NACK, bypass, and in-use directions.
- Link state: UPI clock ticks, L0/L0p/L1 power cycles, PHY init cycles, L1 request/ack/nack activity, and Rx link header matching.
- Message class filters: AD/BL/AK/AKC/IV/TGC rings and REQ/RSP/SNP/WB/NCB/NCS traffic classes appear repeatedly as masks.

Most `M3UPI` entries are package-scoped and experimental, so any consumer should preserve `PerPkg` and `Experimental` metadata when generating documentation or perf alias files.

## Dependencies

This chunk depends on the surrounding JSON array remaining syntactically valid across chunk boundaries. Since both the first and last records are partial from the requested perspective, validation of this chunk alone is not meaningful; validation must use the complete source file or adjacent chunks.

External consumers are Linux perf's pmu-events generation/parsing code and any tests or documentation that expect the standard event fields. The event aliases also depend on Intel uncore PMU semantics for Ice Lake Xeon M3UPI and UPI units; the JSON does not define the hardware behavior itself.

The `PublicDescription` text references related metrics and events outside this slice, including VN ingress not-empty/allocation events, UPI flits transferred, and other RxL/TxL event families that continue after line 16799.

## Risks

- Boundary-fragment risk: line 11746 starts after an object has already begun, and line 16799 cuts off before `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` is complete. A per-chunk parser would report invalid JSON unless it reattaches adjacent lines.
- Repetition risk: many families differ only by `UMask`, suffix, and description text. Mechanical generation or review errors can silently swap descriptions, suffixes, or masks.
- Description/name mismatch risk: the VN credit families around lines 15749-16008 show suspicious mismatches. For example, `BriefDescription` says `WB on BL` while `EventName` is `.NCB`, and later `RSP on BL` while `EventName` is `.WB`. The `UMask` and message-class prose appear to follow the description, so downstream consumers relying on the suffix may misinterpret these aliases.
- Legacy terminology risk: at least the VN1 credit descriptions mention QPI even though this file is UPI-oriented, suggesting copied text that may be semantically stale.
- Experimental-event risk: all visible records are marked `"Experimental": "1"`, so event availability, naming, or semantics may be less stable than non-experimental perf aliases.
- Counter-set risk: most entries allow counters `0,1,2,3`, but RxC packing miss entries use `0,1,2`; tools that assume every event in this file supports all four counters would be wrong.
- Mask-composition risk: aggregate aliases such as `AD_ALL` and `BL_ALL` combine credited and uncredited masks, while narrower aliases use individual bits. Documentation or tooling must avoid treating all suffixes as mutually exclusive single-bit masks.

## Unresolved Cross-Chunk References

- The complete `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` record begins before line 11746.
- The complete `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` record ends after line 16799.
- The `UNC_UPI_RxL_BYPASSED.*`, RxL flit/insert/occupancy, TxL, and remaining UPI link-layer families begin immediately after this chunk and are needed for a full UPI receive/transmit link-layer picture.
- Earlier chunks likely contain the beginning of the RxC occupancy family, including VN0 and the first VN1 variants, plus related not-empty/allocation events referenced by the descriptions.
- Later chunks are needed to determine whether the VN credit description/name mismatch is repeated, corrected, or explained elsewhere in the same source file.
