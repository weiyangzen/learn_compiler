# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-interconnect.json

Source group: `group-004522-de64e0416831`
Grouped report: `Docs/researches/groups/group-004522-de64e0416831_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-interconnect.json`
Purpose: raw event catalog for Sierra Forest interconnect and fabric-related PMUs, spanning mesh-to-memory/interconnect blocks (`B2CMI`, `B2HOT`, `B2UPI`), IRP, MDF, UPI, and UBOX.

Important symbols/configuration:
- Common schema is the same as sibling files, with heavy use of `Unit`, `EventCode`, `UMask`, `PerPkg`, and `Experimental`.
- `B2CMI` covers direct-to-core/direct-to-UPI routing, directory hit/miss/update state transitions, iMC reads/writes, prefetch CAM, and tracker activity.
- `IRP` covers FAF queues, cache occupancy, fast-path rejects/requests, snoop responses, and inbound write-prefetch-like transactions.
- `UPI` defines both Rx and Tx header/flit match families plus power-state/link-state counters (`L1`, `L0p`, flit inserts/occupancy).
- `UBOX` exposes message receipt counters including MSI/IPI/interrupt classes.

Dependencies:
- `srf-metrics.json` directly uses `UNC_UPI_TxL_FLITS.ALL_DATA` for `upi_data_transmit_bw`.
- Several event families here are natural peers to the memory/NUMA/cache metrics in `srf-metrics.json`, but are not directly referenced by the provided formulas.

Integration role:
- This file provides the raw observability for socket-to-socket, mesh-to-memory, and messaging behavior that sits below higher-level bandwidth/latency metrics.
- It complements `uncore-cache.json`: cache/CHA explains request classes and LLC outcomes, while this file explains transport, directory, and inter-socket movement.

Risks:
- Many events are state/filter variants of the same base opcode, so mis-selecting `UMask` can produce plausible but wrong measurements.
- Experimental flags are common, especially in fine-grained directory and UPI match events.
- The semantic density is high: names like `DIRECT2UPI_*`, `DIRECTORY_UPDATE.*`, and `*_BASIC_HDR_MATCH.*` encode routing/protocol behavior that is easy to misuse without hardware context.

Study notes:
- For study, split the file by unit rather than by manifest order: `B2CMI` for memory-side routing and directory behavior, `UPI` for link traffic/protocol visibility, `IRP` for ingress request processing, `UBOX` for system messages.
- The `DIRECTORY_HIT/MISS/LOOKUP/UPDATE` quartet in `B2CMI` is the most coherent submodel here and worth reading together.
- `UNC_UPI_*_FLITS.*` are the most immediately reusable counters for bandwidth-style derivations because they already count transport units directly.
