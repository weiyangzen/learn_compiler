# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/other.json

Source group: `group-004453-574b84ab7389`
Grouped report: `Docs/researches/groups/group-004453-574b84ab7389_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/other.json`
- Purpose: large raw-event table for Power8 events that do not belong to the smaller `pipeline` or `pmc` shards. It covers branch prediction, cache/memory source attribution, pump prediction, marked-load latency sources, queue occupancy, prefetch tracking, transactional memory, VSU/FPU, and translation reload events.
- Important symbols/configuration: schema is `EventCode`, `EventName`, `BriefDescription`, `PublicDescription`. `EventCode` is the ABI-like hardware selector; `EventName` is the symbolic name used by metrics and tools. Naming patterns are systematic: `PM_DATA_*` vs `PM_INST_*`, `ALL_FROM_*` vs `FROM_*`, `MRK_*` for marked events, `DPTEG/IPTEG` for translation reloads, and locality/source suffixes such as `L2`, `L31`, `LL4`, `LMEM`, `RL2L3`, `DL4`, `RMEM`, `MOD`, `SHR`, `NO_CONFLICT`.
- Dependencies: directly feeds `metrics.json`; many metric expressions reference these exact names. Some descriptions explicitly mention MMCR behavior, such as `ALL_*` events including prefetches depending on `MMCR1[16]` or `MMCR1[17]`.
- Integration role: this is the raw Power8 event-name-to-encoding map that lets perf expose architecture counters and lets the metrics file stay symbolic instead of embedding event codes.
- Risks: the table is clearly hand-maintained and contains visible quality issues. There are truncated or garbled `PublicDescription` strings, repeated “42” suffix artifacts, typos, and alias-like duplicate `EventCode` reuse across different names. Some entries also show description drift, where `PublicDescription` does not match the event name.
- Study notes: the fastest way to understand it is by families rather than linearly. Compare `PM_DATA_ALL_FROM_*` with `PM_DATA_FROM_*`, then `PM_INST_*`, then `PM_MRK_*`; that exposes the repository’s main conceptual axes: demand vs all traffic, data vs instruction side, marked vs unmarked, and local/on-chip/remote/distant source topology.
