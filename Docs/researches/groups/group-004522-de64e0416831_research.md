## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/srf-metrics.json`
Purpose: architecture-specific derived metric catalog for Sierra Forest in `perf`, layering human-facing names and units on top of raw core, MSR, and uncore PMU events.

Important symbols/configuration:
- Core schema fields are `MetricName`, `MetricExpr`, `BriefDescription`, optional `MetricGroup`, `MetricThreshold`, `PublicDescription`, and `ScaleUnit`.
- The file mixes simple ratios (`cpi`, `loads_retired_per_instr`) with more structured topdown metrics (`tma_*`), power/c-state metrics, TLB/cache metrics, NUMA locality ratios, bandwidth metrics, and latency formulas.
- Expressions rely on perf metric syntax features beyond plain event names: `msr@...@`, `pcu_0@...@`, `#num_packages`, `#SYSTEM_TSC_FREQ`, `duration_time`, `source_count(...)`, and inline conditionals like `a if cond else 0`.
- Several topdown metrics are defined in terms of other metrics from the same file, creating an internal dependency graph: for example `tma_resource_bound = tma_backend_bound - tma_core_bound`, and many thresholds reference sibling `tma_*` metrics.

Dependencies:
- Cross-file visible dependencies include uncore cache/interconnect events such as `UNC_CHA_TOR_INSERTS.*`, `UNC_CHA_REQUESTS.*`, `UNC_CHA_CLOCKTICKS`, `UNC_UPI_TxL_FLITS.ALL_DATA`.
- Many expressions also reference events not defined in this subset, including core events (`CPU_CLK_UNHALTED.*`, `INST_RETIRED.ANY`, `TOPDOWN_*`) and other uncore units (`UNC_M_CAS_COUNT_*`, `UNC_IIO_*`, `UNC_P_*`), so correctness depends on the broader Sierra Forest PMU event set.

Integration role:
- This is the user-facing layer for `perf stat`-style reporting: raw event catalogs feed these formulas, and these formulas normalize counts into percentages, bandwidth, latency, IPC/CPI, NUMA ratios, and topdown diagnoses.

Risks:
- Many expressions divide by counters that may be zero or absent; only a few guard explicitly against zero (`smi_cycles`).
- String-level coupling is strict: any rename or mismatch in upstream raw event names breaks formulas silently or at parse time.
- Threshold logic is embedded in data; changing one foundational metric can alter perf’s diagnostic highlighting.
- Metrics using occupancy/count/time normalization are sensitive to package count and source multiplicity assumptions.

Study notes:
- Read the file as three layers: raw counter normalization, domain metrics (power/cache/TLB/IO/memory), then `tma_*` topdown decomposition.
- The `io_*`, `llc_*`, `memory_*`, and `numa_*` metrics are the clearest bridge from raw uncore events to actionable platform behavior.
- `tma_info_system_cpu_utilization` is reused as the implementation of `cpu_utilization`, showing intentional aliasing rather than duplication.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cache.json`
Purpose: raw event definition catalog for Sierra Forest cache/home-agent uncore PMUs, primarily `CHA` and `CHACMS`, with exhaustive filters for LLC lookups, TOR activity, snoop/filter state, directory behavior, and IO/CXL traffic.

Important symbols/configuration:
- Core fields are `EventName`, `EventCode`, `Counter`, `Unit`, with optional `UMask`, `PortMask`, `PublicDescription`, `PerPkg`, and `Experimental`.
- `PerPkg: "1"` is universal here, indicating package-scoped accounting.
- `Unit` distinguishes programming domains: mostly `CHA`, with a few `CHACMS`.
- A major structural pattern is mirrored `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` families, using parallel filter encodings but different event codes (`0x35` vs `0x36`).
- The catalog is heavily taxonomy-driven: `IA` vs `IO`, `HIT` vs `MISS`, `LOCAL` vs `REMOTE`, DDR/PMM/CXL targets, and opcode classes (`DRD`, `RFO`, `ITOM`, `WCIL`, `PCIRDCUR`, etc.).

Dependencies:
- `srf-metrics.json` directly consumes several events from here, including `UNC_CHA_TOR_INSERTS.IO_*`, `UNC_CHA_TOR_INSERTS.IA_MISS_*`, `UNC_CHA_REQUESTS.READS_*`, `UNC_CHA_REQUESTS.WRITES_*`, and `UNC_CHA_CLOCKTICKS`.
- Occupancy-style latency metrics depend on pairing `TOR_OCCUPANCY` counters with corresponding `TOR_INSERTS` counters and time bases like `UNC_CHA_CLOCKTICKS`.

Integration role:
- This file is the raw programmable substrate for Sierra Forest uncore cache analysis in perf. Metrics and ad hoc perf commands can target these names to study LLC access patterns, IO coherence traffic, snoop-filter pressure, and local/remote memory routing.

Risks:
- The giant hex `UMask` values encode complex filter combinations; they are hard to audit and easy to mistype.
- Many entries are marked `Experimental`, so downstream consumers should expect instability or reduced documentation confidence.
- Some events have constrained counters (`Counter: "0"` for many occupancy events), which matters for multiplexing and simultaneous collection.
- The catalog is large and repetitive; name collisions or copy/paste filter mistakes would be difficult to spot by inspection.

Study notes:
- The clearest way to navigate is by family: `LLC_LOOKUP`, `REQUESTS`, `TOR_INSERTS`, `TOR_OCCUPANCY`, `LLC_VICTIMS`, `REMOTE_SF`, `SF_EVICTION`, `OSB`.
- The `TOR_INSERTS`/`TOR_OCCUPANCY` mirroring is especially important: it enables both throughput and average-latency style derived metrics.
- This file also exposes Sierra Forest’s broader memory fabric concerns: not just CPU cache traffic, but IO coherence and CXL-targeted transactions.

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cxl.json`
Purpose: minimal raw event catalog for Sierra Forest CXL-related uncore units in this subset.

Important symbols/configuration:
- Defines only three events:
  - `UNC_B2CXL_CLOCKTICKS` on unit `B2CXL`
  - `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA` on unit `CXLCM`
  - `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` on unit `CXLDP`
- Fields follow the same perf PMU-event schema as sibling files: `EventCode`, `EventName`, `Counter`, `PerPkg`, `Unit`, optional `UMask`.

Dependencies:
- No metric in the provided `srf-metrics.json` directly references these names.
- They still fit the same architecture-wide event namespace and can be composed into future derived metrics or direct perf event collection.

Integration role:
- Supplies the CXL-specific raw counters for link/domain clocking and data-path buffer/allocation activity, complementing the much richer CXL-related `CHA` TOR entries in `uncore-cache.json`.

Risks:
- Coverage is extremely narrow in this subset; anyone studying CXL behavior would need the rest of the Sierra Forest PMU catalog to avoid blind spots.
- Because the file is small, missing companion occupancy or bandwidth events are more noticeable than in the other catalogs.

Study notes:
- The units suggest three distinct CXL observation points: a bridge clock domain (`B2CXL`), a coherency/memory receive packing buffer (`CXLCM`), and a transmit-side data path (`CXLDP`).
- Treat this as enabling infrastructure rather than a full analysis surface by itself.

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
