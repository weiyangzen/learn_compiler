# Chunk Research: chunk_a4b496cb446b_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 1-6281

## Scope And Role

This chunk is the opening portion of the Cascade Lake X perf PMU event table for uncore interconnect-related events. It is declarative JSON consumed by the Linux `tools/perf/pmu-events` pipeline rather than executable code. Each JSON object is an event descriptor that perf can expose by name, map to a PMU unit, and encode into uncore event selector fields.

Lines 1-6281 include 599 visible `EventName` entries: 76 `IRP` (`UNC_I_*`) events, 445 `M2M` (`UNC_M2M_*`) events, and 78 complete or partially visible `M3UPI` (`UNC_M3UPI_*`) events. The chunk begins at the JSON array opener and ends inside the `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB` object; that object and the surrounding `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family continue in the next chunk.

## APIs And Data Contracts

The API surface is the perf PMU event descriptor schema used by the x86 PMU event generator:

- `EventName` is the user-facing symbolic perf event name, grouped by unit and event family, for example `UNC_I_COHERENT_OPS.RFO`, `UNC_M2M_DIRECTORY_HIT.CLEAN_S`, or `UNC_M3UPI_HORZ_RING_AD_IN_USE.LEFT_EVEN`.
- `Unit` selects the uncore PMU block that owns the event. This chunk uses `IRP`, `M2M`, and `M3UPI`.
- `EventCode` is the hardware event select value, represented as a stringified hex value.
- `UMask` is the unit mask selector. Families commonly share one `EventCode` and distinguish subevents with one-bit or aggregate masks.
- `Counter` restricts which counters in the unit can count the event. `IRP` events generally use counters `0,1`; `M2M` events generally use `0,1,2,3`; `M3UPI` events generally use `0,1,2`, with a visible exception where `UNC_M3UPI_AG1_BL_CRD_OCCUPANCY.*` uses only counter `0`.
- `PerPkg: "1"` marks the events as package-scoped uncore measurements.
- `BriefDescription` and optional `PublicDescription` provide perf help text. Some events only have brief text; others carry detailed topology or queue semantics.
- `Experimental: "1"` marks most visible events as experimental. A few IRP events such as `UNC_I_CACHE_TOTAL_OCCUPANCY.MEM`, `UNC_I_COHERENT_OPS.PCITOM`, `UNC_I_COHERENT_OPS.RFO`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_OCCUPANCY`, and `UNC_I_TRANSACTIONS.WRITES` are visible without the experimental flag.
- `Deprecated: "1"` appears on selected credit-cycle events: `UNC_M2M_RPQ_CYCLES_NO_SPEC_CREDITS.CHN0..CHN2` and `UNC_M2M_WPQ_CYCLES_NO_REG_CREDITS.CHN0..CHN2`.

There are no `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `MSRIndex`, `MSRValue`, `EdgeDetect`, or similar derived metric/configuration fields in this line range.

## Event Families Covered

### IRP events, lines 1-775

The `UNC_I_*` descriptors cover inbound request pipeline and coherent traffic behavior:

- Cache and request occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*`, `UNC_I_FAF_OCCUPANCY`, `UNC_I_P2P_OCCUPANCY`, `UNC_I_TxS_REQUEST_OCCUPANCY`, and transmit cache occupancy families for BL DRS/NCB/NCS traffic.
- Clock and queue activity: `UNC_I_CLOCKTICKS`, `UNC_I_FAF_FULL`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_TRANSACTIONS`, `UNC_I_P2P_INSERTS`, and `UNC_I_IRP_ALL.*`.
- Coherency operations: `UNC_I_COHERENT_OPS.*` distinguishes CLFLUSH, CRd, DRd, PCI read/current, PCI-to-modified, RFO, PCIDCAHINT, and writeback-modified-to-invalid variants.
- Miscellaneous fast/slow path and secondary insert events: `UNC_I_MISC0.*` and `UNC_I_MISC1.*`.
- Peer-to-peer transaction classes: `UNC_I_P2P_TRANSACTIONS.*` distinguishes completions, local/remote, target-match, messages, reads, and writes.
- Snoop responses and transaction classes: `UNC_I_SNOOP_RESP.*` and `UNC_I_TRANSACTIONS.*` group hit/miss/snoop-code/snoop-data/snoop-invalidate responses and atomic/read/write/prefetch transaction classes.
- Transmit-side stalls and inserts: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*`.

### M2M events, lines 776-5426

The `UNC_M2M_*` descriptors dominate the chunk and describe mesh-to-memory or memory-side interconnect state:

- Agent credit acquisition and occupancy: `AG0`/`AG1`, `AD`/`BL`, `CRD_ACQUIRED`, `CREDITS_ACQUIRED`, and `CRD_OCCUPANCY` families enumerate target groups `TGR0..TGR5`.
- Bypass and direct routing decisions: `BYPASS_M2M_Egress`, `BYPASS_M2M_INGRESS`, `DIRECT2CORE_*`, and `DIRECT2UPI_*`.
- Directory state events: `DIRECTORY_HIT`, `DIRECTORY_MISS`, `DIRECTORY_LOOKUP`, and `DIRECTORY_UPDATE` split clean/dirty and A/I/P/S state transitions.
- Horizontal and vertical ring utilization: `HORZ_RING_*_IN_USE`, `VERT_RING_*_IN_USE`, `RING_BOUNCES_*`, `RING_SINK_STARVED_*`, and `RING_SRC_THRTL` track AD, AK, BL, and IV ring directions, sides, and even/odd rings.
- IMC and PMM traffic: `IMC_READS.*`, `IMC_WRITES.*`, `PMM_RPQ_CYCLES_REG_CREDITS.CHN*`, and `PMM_WPQ_CYCLES_REG_CREDITS.CHN*`.
- Prefetch CAM and tracker state: `PREFCAM_*`, `TRACKER_*`, `TRACKER_PENDING_OCCUPANCY`, `WRITE_TRACKER_*`, `RPQ_*`, and `WPQ_*`.
- Receiver-side queues and routers: `RxC_*`, `RxR_BUSY_STARVED.*`, `RxR_BYPASS.*`, `RxR_CRD_STARVED.*`, `RxR_INSERTS.*`, and `RxR_OCCUPANCY.*`.
- Transmit cache/router state: `TxC_AD_*`, `TxC_AK*`, `TxC_BL*`, `TxR_HORZ_*`, and `TxR_VERT_*` cover credits, full/non-empty cycles, inserts, nacks, occupancy, bypass, starvation, and sideband traffic.
- Credit-stall and tag-hit events: `STALL_NO_TxR_HORZ_CRD_*`, `TAG_HIT.*`, `TGR_AD_CREDITS`, and `TGR_BL_CREDITS`.

Several `M2M` families are regular enumerations over channels (`CH0..CH2`), target groups (`TGR0..TGR5`), traffic classes (`AD_BNC`, `AD_CRD`, `AK_BNC`, `BL_BNC`, `BL_CRD`, `IV_BNC`), CMS instances (`CMS0`, `CMS1`), and ring directions/sides.

### M3UPI events, lines 5431-6281

The visible `UNC_M3UPI_*` entries begin a parallel event space for M3-to-UPI interconnect behavior:

- `AG0` and `AG1` AD/BL credit families mirror the early `M2M` target-group structure with `TGR0..TGR5`.
- `CHA_AD_CREDITS_EMPTY.*` splits empty CHA AD credits by request, snoop, VNA, and writeback subtypes.
- `CLOCKTICKS` and `CMS_CLOCKTICKS` provide unit clock counters.
- `D2C_SENT` and `D2U_SENT` count direct-to-core and direct-to-UPI sends.
- `EGRESS_ORDERING.*`, `FAST_ASSERTED.*`, and `HORZ_RING_*_IN_USE.*` expose ordering and ring activity for AD, AK, BL, and IV rings.
- `M2_BL_CREDITS_EMPTY.*` starts at line 6240. Complete visible entries include `IIO0_IIO1_NCB`, `IIO2_NCB`, `IIO3_NCB`, and `IIO4_NCB`; `IIO5_NCB` starts at line 6280 but is incomplete in this chunk.

## Control Flow Implied By The Data

There is no local control flow in this JSON file. The runtime flow is external and data-driven:

1. Perf's PMU event tooling parses this JSON file as an array of event descriptor objects.
2. The event generator or runtime event resolver associates `Unit` with an uncore PMU type and exposes `EventName` aliases to users.
3. When a user requests an event, perf combines `EventCode`, `UMask`, and any supported descriptor flags into the hardware config accepted by the corresponding uncore PMU driver.
4. Counter allocation honors the descriptor's `Counter` list. If the chosen PMU counter is not listed, scheduling the event can fail or require a different counter.
5. `PerPkg` affects aggregation and scoping: events measure package-level uncore units rather than per-thread core PMUs.
6. `Deprecated` and `Experimental` are advisory metadata for event visibility, documentation, and user expectations; they do not define local code branches here.

## State Represented

- IRP state: outstanding read/write occupancy, coherent operation counts, fire-and-forget queue occupancy/inserts, peer-to-peer traffic, snoop responses, transaction classes, and transmit queue stalls.
- M2M state: AD/AK/BL/IV ring utilization, credit acquisition/occupancy, bypass decisions, directory hit/miss/update states, IMC/PMM read/write traffic, prefetch CAM pressure, RPQ/WPQ credit pressure, tracker occupancy, receive/transmit router occupancy, nacks, and starvation.
- M3UPI state: M3UPI agent credit pressure, CHA AD credit emptiness, direct send activity, egress ordering, fast assertions, horizontal ring use, and the beginning of M2 BL credit-empty masks.
- Descriptor metadata state: per-unit counter constraints, package scope, experimental/deprecated classification, and brief/public event descriptions.

## Dependencies And Integration Points

- This file depends on the Linux perf PMU event JSON schema used under `tools/perf/pmu-events`. The schema is implicit in the generator and perf tooling, not declared in this file.
- It integrates with the `cascadelakex` architecture PMU event directory. Other JSON files in that directory likely supply core, memory-controller, UPI, and additional uncore events that are merged into generated event tables.
- Hardware meanings are externally defined by Intel Cascade Lake X uncore PMU documentation and by the kernel/perf uncore PMU drivers that interpret event select, umask, unit, and counter availability.
- Event families share hardware selectors: many subevents with the same `EventCode` differ only by `UMask`. Consumers and documentation generators must preserve both fields, not deduplicate by name prefix or event code alone.
- Later chunks of this same file are required to complete the `M3UPI` section and the JSON array syntax.

## Risks And Edge Cases

- The line range ends in the middle of a JSON object. A parser cannot process lines 1-6281 alone as valid JSON, and any chunk-level tooling must treat the boundary as partial.
- `EventCode` and `UMask` are strings, not numeric JSON values. Consumers must parse the hex strings according to the perf event schema.
- Repeated descriptions and regular masks make copy/paste or generator mistakes hard to spot manually. Examples include repeated ring topology text and repeated credit-empty descriptions across many subevents.
- Some family names encode mixed capitalization, such as `UNC_M2M_BYPASS_M2M_Egress`, which may surprise tools that assume all-uppercase event family tokens.
- `Counter` constraints vary by unit and occasionally by family. The visible `UNC_M3UPI_AG1_BL_CRD_OCCUPANCY.*` entries use only counter `0`, unlike most other `M3UPI` entries using `0,1,2`.
- Deprecated events remain present and must not be silently removed by documentation or conversion tools unless the consuming policy explicitly filters them.
- Experimental events dominate this chunk. Treating experimental metadata as unsupported would hide most of the file's interconnect coverage.
- Ring direction and side naming is topology-sensitive. Public descriptions explain that left/right, up/down, even/odd, and clockwise/counter-clockwise relationships differ by ring side; summaries that collapse these names can mislead performance analysis.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB` starts at line 6280 and is incomplete at line 6281; its remaining fields are visible only in the next chunk.
- The full `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family is not complete here. Later entries include additional masks such as NCS and selected M2p BL credit variants, based on the immediate continuation visible past this range.
- The complete JSON array close and any additional units/families after early `M3UPI` are outside this chunk.
- The perf event generator, schema validation, generated C tables, and uncore PMU driver code that consume these descriptors are outside this source file.
