## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-cache.json`

This file is a Broadwell-DE uncore PMU event table for `perf`, covering `CBOX` cache-coherency/ring/TOR metrics and `HA` home-agent metrics. Each JSON object defines a symbolic perf event with fields such as `EventName`, `EventCode`, optional `UMask`, allowed `Counter` set, `Unit`, and `PerPkg=1`, so the table is effectively a hardware encoding database rather than executable logic.

Important structure and symbols:
- `Unit` splits the file into two distinct PMU domains: `CBOX` and `HA`.
- `Counter` is semantically important: many events allow `0,1,2,3`, but several occupancy events are `Counter: "0"` only, which matches the descriptions warning that some occupancy measurements are capturable only on counter 0.
- Several event families share one `EventCode` and vary by `UMask` and extra filter programming: `UNC_C_LLC_LOOKUP.*`, `UNC_C_LLC_VICTIMS.*`, `UNC_C_TOR_INSERTS.*`, `UNC_C_TOR_OCCUPANCY.*`, `UNC_H_REQUESTS.*`, `UNC_H_SNOOP_RESP.*`, ring-usage families, and tracker/credit families.
- The descriptions explicitly reference external filter/config registers such as `Cn_MSR_PMON_BOX_FILTER.{opc,nid}`, `Cn_MSR_PMON_BOX_FILTER1.nid`, and CBo global control bits for LLC state matching. Those registers are not defined here, but they are required for many events to produce meaningful counts.

Dependencies and integration role:
- This data depends on Broadwell-DE uncore PMU hardware semantics and on perf’s JSON event ingestion path that turns these records into user-visible aliases and raw event encodings.
- It integrates as the architecture/model-specific catalog used by `perf list`/`perf stat` for Broadwell-DE, especially for ABI-relevant raw-event construction in uncore monitoring.
- The file also encodes operational knowledge in `PublicDescription`, including which subevent combinations are valid and which filters must be programmed alongside the raw event.

Risks and caveats visible in the data:
- Many events are not self-sufficient: a valid `EventCode`/`UMask` may still count nothing or count the wrong thing unless extra filter state is set exactly as described.
- Some families explicitly allow only a subset of subevent combinations; that validation is not encoded structurally in JSON, so misuse is easy.
- There are documentation inconsistencies and likely copy/paste artifacts, for example labels like `UNC_C_LLC_VICTIMS.I_STATE` described as “Lines in S State”, `UNC_H_IGR_NO_CREDIT_CYCLES.AD_QPI2` described as BL/QPI, and some repetitive IPQ/IRQ wording mismatches. Consumers should trust the hardware spec over prose if behavior diverges.
- Ring-direction semantics are topology-sensitive; the descriptions note that `UP`/`DN`, `CW`/`CCW`, and even/odd polarity differ by ring side and socket layout, so naive aggregation can be misleading.

Study notes:
- The `CBOX` half is organized around LLC lookups/victims, ingress/egress queue pressure, ring usage/bounces/starvation, SBo credits, and TOR inserts/occupancy.
- The `HA` half focuses on snoop flow, directory behavior, tracker occupancy/fullness, iMC credit pressure, ring egress behavior, OSB/direct2core optimizations, and request locality.
- The recurring pattern is “same opcode, many filtered views”; understanding the shared event family is more important than memorizing each alias individually.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-interconnect.json`

This file is the Broadwell-DE perf event table for uncore interconnect-facing blocks, mainly `IRP` and `UBOX`. It defines symbolic encodings for PCIe/ring-facing request flow, cache-coherent interconnect operations, ingress/egress pressure, snoop responses, and a smaller set of uncore-box control/message events.

Important structure and symbols:
- `Unit` cleanly partitions the file into `IRP` and `UBOX` event namespaces.
- As in the cache file, the encoding model is `EventCode` plus optional `UMask`, with `Counter` constraints and `PerPkg=1`.
- `IRP` families include cache occupancy (`UNC_I_CACHE_TOTAL_OCCUPANCY.*`), coherent op classification (`UNC_I_COHERENT_OPS.*`), miscellaneous fastpath/timeout state (`UNC_I_MISC0.*`, `UNC_I_MISC1.*`), ingress occupancy/fullness (`UNC_I_RxR_*`), snoop response classes (`UNC_I_SNOOP_RESP.*`), inbound request classes (`UNC_I_TRANSACTIONS.*`), and outbound/request-credit stalls (`UNC_I_TxR_*`).
- `UBOX` entries are fewer and mostly represent thread-filtered uncore/core signaling or filter matches; descriptions mention external selectors like `IRP_PmonFilter.OrderingQ` and `NCUPMONCTRLGLCTR.ThreadID`.

Dependencies and integration role:
- This table depends on perf’s PMU-event JSON loader and on Broadwell-DE IRP/UBOX PMU register definitions elsewhere in the kernel/perf stack.
- It integrates as the model-specific source for naming and encoding interconnect and uncore-box events exposed to userspace tools.
- Several descriptions imply dependence on separate filter registers not expressible in the base JSON record, especially source-port filtering and per-thread UBOX filtering.

Risks and caveats visible in the data:
- Some events require sideband configuration to be useful, especially `SOURCE`-qualified occupancy/transaction events and UBOX thread-filtered events.
- The `IRP` transaction description explicitly notes a “special filtering equation” with OR-reduction of request type plus optional AND qualification by source; that behavior is critical but only documented in prose.
- There are visible wording/quality issues, such as `PCIDCAHin5t`, repeated “Outbound Read Requests” labels for both `UNC_I_TxR_DATA_INSERTS_NCB` and `.NCS`, and some descriptions that appear generic or copied across related events. Interpretation should be cautious where prose is imprecise.
- Because these are occupancy/fullness counters, counter semantics can differ between “insert count”, “cycles full”, and “accumulated occupancy”; mixing them without normalization would mislead analysis.

Study notes:
- `IRP` events are best read as queueing and protocol-traffic instrumentation for the ring-to-PCIe path: request classes in, snoop/coherency handling inside, request/data traffic out.
- `UBOX` events are more control-plane oriented: filter matches, monitor/trap/machine-check delivery, PHOLD, and RACU requests.
- The file is smaller than `uncore-cache.json`, but the same pattern applies: event families reuse an opcode and vary meaning mostly through `UMask` plus out-of-band filter registers.
