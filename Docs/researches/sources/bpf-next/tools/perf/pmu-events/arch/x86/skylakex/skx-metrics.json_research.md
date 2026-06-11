# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/skx-metrics.json

Source group: `group-004527-4b19a5dcf804`
Grouped report: `Docs/researches/groups/group-004527-4b19a5dcf804_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/skx-metrics.json`

- **Purpose:** JSON metric catalog for `perf` on Intel Skylake Xeon / Skylake-X (`skylakex`). It defines named derived metrics, not raw events: residency, CPI/frequency/utilization, cache/TLB behavior, NUMA/memory/IO bandwidth, TSX, uncore/UPI, and a very large Topdown Microarchitecture Analysis (TMA) tree.

- **Important schema/symbols:** Each object is a metric definition keyed mainly by `MetricName` and `MetricExpr`, with optional `BriefDescription`, `PublicDescription`, `MetricGroup`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`. `MetricExpr` uses perf’s metric expression language plus event selectors like `cpu@...@`, `cha@...@`, `imc_0@...@`, `msr@...@`, `power@...@`, `cstate_core@...@`, and builtins such as `duration_time`, `#SMT_on`, `#num_packages`, `#num_dies`, `#num_cpus_online`, `#SYSTEM_TSC_FREQ`.

- **Configuration/modeling details:** Event names are heavily model-specific and include escaped characters for JSON and perf parsing, e.g. `\\-`, `\\,`, `\\=`. Many expressions encode SKX-specific uncore details: CHA TOR occupancy/inserts, IMC CAS counts, IIO bandwidth parts, UPI flits, AVX license levels, and Topdown level/group taxonomy (`TopdownL1`..`TopdownL6`, `tma_L*_group`, issue/bottleneck subgroup tags).

- **Dependency surface:** This file depends on perf’s PMU-events ingestion pipeline and on kernel/CPU support for the referenced core, uncore, MSR, power, cstate, and transactional events. A large fraction of metrics are derived from other derived metrics (`tma_*` depends on many sibling/parent `tma_*` metrics), so naming stability is effectively part of the local ABI.

- **Integration role:** It is the SKX architecture-specific metric source that `perf stat`/metric mode uses to expose readable high-level performance diagnostics. The TMA definitions form a hierarchy: top-level slots (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`), then progressively narrower causes and “info” helpers for drill-down and threshold-based highlighting.

- **Visible risks:** Many formulas divide by counters or sums without explicit guards, so zero denominators or unsupported counters can produce invalid/unstable values. Multiplexing sensitivity is visible via `tma_info_system_mux`; many metrics also mix core and uncore domains, so short runs or grouped collection constraints (`NO_GROUP_EVENTS`, `NO_GROUP_EVENTS_NMI`) can materially affect accuracy.

- **Visible data-quality issues:** There are a few suspicious definitions worth checking against upstream intent:
  - `tma_info_system_io_read_bw` uses `MEM_WRITE` parts, while `tma_info_system_io_write_bw` uses `MEM_READ` parts; that looks inverted relative to the names and earlier `io_bandwidth_read`/`io_bandwidth_write`.
  - `tma_info_pipeline_execute` has `BriefDescription: "Mem;Backend;CacheHits"`, which looks like an accidental group string, not prose.
  - Some expressions algebraically simplify in odd ways, e.g. terms like `tma_other_nukes / tma_other_nukes`, suggesting possible copy/edit mistakes or fragile assumptions about nonzero values.

- **Study notes:** Read this file in layers:
  1. Start with simple standalone metrics (`cpi`, `cpu_operating_frequency`, `memory_bandwidth_*`, `uncore_frequency`, TSX metrics).
  2. Then trace TMA roots (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`).
  3. Follow one subtree at a time, especially memory (`tma_memory_bound` -> `tma_l1/l2/l3/dram_bound` -> bandwidth/latency/TLB/synchronization leaves).
  4. Treat `tma_info_*` metrics as reporting aids and normalization helpers rather than primary bottleneck categories.
