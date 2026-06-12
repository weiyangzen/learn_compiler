# Chunk Research: chunk_c2bf98a14e88_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`  
Line range: 1-6273

## Scope

This chunk is the opening portion of a Linux perf PMU event JSON table for SkylakeX uncore interconnect events. It begins the top-level JSON array at line 1 and covers 597 complete event objects plus the beginning of one additional event object whose `EventName` appears at line 6273 but whose remaining fields are outside this range.

The covered units are:

- `IRP`: 76 complete events for inbound request path, IIO/coherent operations, snoop responses, P2P queues, transactions, and IRP egress queues.
- `M2M`: 433 complete events for mesh-to-memory/CMS credit tracking, directory behavior, ring traffic, queue occupancy, tracker occupancy, and Tx/Rx ring pipeline state.
- `M3UPI`: 88 complete events plus one partial event start for M3-to-UPI/CMS credit, CHA/M2 credit, flit, and horizontal ring state.

## APIs And Data Schema

The primary API surface is declarative: each JSON object defines a perf event consumed by `tools/perf/pmu-events/jevents.py` and emitted into generated `pmu-events.c` data used by perf. Fields visible in this chunk include:

- `EventName`: user-facing perf event selector, e.g. `UNC_I_TRANSACTIONS.READS`, `UNC_M2M_DIRECTORY_HIT.CLEAN_A`, `UNC_M3UPI_MULTI_SLOT_RCVD.AD_SLOT0`.
- `EventCode`: hardware event select value, generally a hex string.
- `UMask`: unit-mask selector for sub-events, present for most grouped events but absent on some single-selector events such as clockticks or queue-wide counters.
- `Counter`: allowed counter indexes, commonly `0,1` for `IRP`, `0,1,2,3` for `M2M`, and `0,1,2` for `M3UPI`.
- `Unit`: uncore PMU block name (`IRP`, `M2M`, `M3UPI`) used to bind the event to the right PMU instance.
- `PerPkg`: package-scoped counting marker, almost always `1` in this chunk.
- `Experimental`: marks many events as experimental, affecting how tooling and users should treat stability.
- `BriefDescription` and `PublicDescription`: short and long descriptions surfaced by perf list/help output.

No metric fields such as `MetricName` or `ScaleUnit` appear in this chunk. These are raw PMU event definitions rather than derived metric formulas.

## Event Families

The `IRP` section covers:

- Cache and queue occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*`, `UNC_I_FAF_*`, `UNC_I_P2P_*`, and `UNC_I_TxS_REQUEST_OCCUPANCY`.
- Coherent operations: `UNC_I_COHERENT_OPS.*` for CL flushes, coherent reads, PCI reads, PCIITOM, RFO, and writeback/invalidation classes.
- Miscellaneous IRP state: `UNC_I_MISC0.*`, `UNC_I_MISC1.*`, and aggregate insert counters under `UNC_I_IRP_ALL.*`.
- Snoop responses: `UNC_I_SNOOP_RESP.*` for hit/miss and snoop opcode/data/invalidate categories.
- Inbound transactions: `UNC_I_TRANSACTIONS.*` for reads, writes, write prefetch/fast path, read prefetches, atomics, and other request types.
- Egress queues and credit stalls: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*`.

The `M2M` section is the largest part of the chunk and covers:

- CMS agent credit acquisition and occupancy by agent, lane type, and transgress target: `UNC_M2M_AG0_*`, `UNC_M2M_AG1_*`, and `UNC_M2M_TGR_*`.
- Bypass/direct routing events: `UNC_M2M_BYPASS_*`, `UNC_M2M_DIRECT2CORE_*`, and `UNC_M2M_DIRECT2UPI_*`.
- Directory behavior: `UNC_M2M_DIRECTORY_HIT.*`, `UNC_M2M_DIRECTORY_MISS.*`, `UNC_M2M_DIRECTORY_LOOKUP.*`, and `UNC_M2M_DIRECTORY_UPDATE.*`.
- Ring utilization and backpressure: `UNC_M2M_HORZ_RING_*`, `UNC_M2M_VERT_RING_*`, `UNC_M2M_RING_BOUNCES_*`, `UNC_M2M_RING_SINK_STARVED_*`, `UNC_M2M_RING_SRC_THRTL`, and `UNC_M2M_FAST_ASSERTED.*`.
- IMC read/write traffic and queue credits: `UNC_M2M_IMC_READS.*`, `UNC_M2M_IMC_WRITES.*`, `UNC_M2M_RPQ_*`, and `UNC_M2M_WPQ_*`.
- Tracker and prefetch CAM state: `UNC_M2M_TRACKER_*`, `UNC_M2M_WRITE_TRACKER_*`, and `UNC_M2M_PREFCAM_*`.
- Receive/transmit pipeline state: `UNC_M2M_RxC_*`, `UNC_M2M_RxR_*`, `UNC_M2M_TxC_*`, `UNC_M2M_TxR_HORZ_*`, `UNC_M2M_TxR_VERT_*`, and related no-credit/starvation counters.

The covered `M3UPI` section mirrors part of the M2M/CMS schema for UPI-facing traffic:

- CMS agent AD/BL credit acquisition and occupancy by transgress target: `UNC_M3UPI_AG0_*` and `UNC_M3UPI_AG1_*`.
- CHA and M2 credit pressure: `UNC_M3UPI_CHA_AD_CREDITS_EMPTY.*` and `UNC_M3UPI_M2_BL_CREDITS_EMPTY.*`.
- Clock and directional sent events: `UNC_M3UPI_CLOCKTICKS`, `UNC_M3UPI_CMS_CLOCKTICKS`, `UNC_M3UPI_D2C_SENT`, and `UNC_M3UPI_D2U_SENT`.
- Ring and flit state: `UNC_M3UPI_HORZ_RING_*`, `UNC_M3UPI_MULTI_SLOT_RCVD.*`, `UNC_M3UPI_FAST_ASSERTED.*`, and the start of `UNC_M3UPI_RING_BOUNCES_HORZ.*`.

## Control Flow

There is no executable control flow in this source file. Build/runtime flow is external:

1. The perf build system includes `tools/perf/pmu-events/arch` JSON files as inputs.
2. `tools/perf/pmu-events/jevents.py` reads event dictionaries and normalizes fields such as `EventName`.
3. Generated `pmu-events.c` exposes the table through perf's PMU event map.
4. Runtime perf commands such as `perf list` and `perf stat -e <event>` consume the generated event data and map the selected event to the relevant uncore PMU unit, event code, unit mask, and counter constraints.

The only ordering dependency inside this chunk is JSON array/object syntax and grouping by hardware unit/family. Event order is useful for readability and generated output stability, but the event names and field values are the semantic contract.

## State And Semantics

This chunk represents hardware counter configuration state, not software state. The state encoded by each complete event includes:

- The target uncore PMU block through `Unit`.
- The hardware selector through `EventCode` plus optional `UMask`.
- Counter scheduling constraints through `Counter`.
- Package aggregation through `PerPkg`.
- Stability classification through `Experimental`.
- Human-readable semantics through descriptions.

Many event families share one `EventCode` and differentiate sub-events only by `UMask`; examples include IRP transactions (`0x11`), M2M directory hit/miss/update families, M2M/M3UPI ring in-use events, and M3UPI multi-slot flit events (`0x3E`). Tooling must preserve the exact `UMask` values to avoid collapsing distinct sub-events.

Occupancy and cycles-full events are accumulated over cycles, while insert/acquired/transaction events count occurrences. Public descriptions sometimes imply derived ratios, such as using occupancy with insert/allocation counters to estimate average latency; no such derived metrics are defined in this chunk.

## Dependencies

Visible dependencies include:

- Linux perf PMU event JSON schema and generated-code path under `tools/perf/pmu-events`.
- `jevents.py` and related build rules that parse these JSON objects into C event tables.
- The SkylakeX model directory and x86 PMU mapfile machinery that selects this table for matching CPUs.
- Hardware PMU semantics for SkylakeX uncore units `IRP`, `M2M`, and `M3UPI`.
- Intel uncore interconnect terminology used by event names/descriptions: AD, AK, BL, IV rings; CMS agents; transgress targets; CHA/IIO/IMC/M2/UPI; NCB/NCS; directory states.

## Risks And Edge Cases

- The requested range is not a standalone valid JSON document: it starts the file but stops mid-object at line 6273. Consumers must parse the full source file, not this line range alone.
- The partial `UNC_M3UPI_RING_BOUNCES_HORZ.AK` object has only `BriefDescription`, `Counter`, `EventCode`, and `EventName` visible in this chunk; its `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit` fields continue after the range.
- Most entries are marked `Experimental`, so downstream documentation should avoid implying stable architectural guarantees for those events.
- Counter constraints differ by unit (`IRP` 0-1, `M2M` 0-3, `M3UPI` 0-2). Incorrectly treating all events as schedulable on all counters would produce invalid or unreliable perf event programming.
- Several grouped events rely on repeated `EventCode` values with different `UMask` values; deduplicating by `EventCode` alone would lose event definitions.
- Some descriptions contain typos or dense hardware jargon, for example `PCIDCAHin5t` in the brief description for `UNC_I_COHERENT_OPS.PCIDCAHINT`; automated docs should preserve event names but may need review before presenting descriptions as polished prose.
- A few event families have asymmetric suffix coverage in this chunk, such as selected multi-slot flit masks and ring/starvation families. This may be intentional hardware coverage, but cross-file comparison is needed before treating omissions as errors.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_RING_BOUNCES_HORZ.AK` begins at lines 6269-6273 and continues in the next chunk.
- Sibling M3UPI ring bounce events following `AD` and `AK`, including at least `BL` and `IV`, are outside the requested range.
- Additional `M3UPI` ring, receive/transmit, packet, and UPI-specific event families likely continue beyond line 6273 and must be researched in later chunks before summarizing the whole `uncore-interconnect.json` file.
- The top-level JSON array closes after this chunk; this chunk cannot establish final file-level completeness or schema validity on its own.
