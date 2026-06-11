# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/uncore-interconnect.json

Source group: `group-004468-fc1b5074595f`
Grouped report: `Docs/researches/groups/group-004468-fc1b5074595f_research.md`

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
