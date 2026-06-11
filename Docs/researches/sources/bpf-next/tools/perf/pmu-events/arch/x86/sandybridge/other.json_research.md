# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/other.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/other.json`
- Purpose: small misc event set for privilege-level cycles, hardware prefetch request misses, and lock-duration accounting.
- Important symbols/config: `CPL_CYCLES.RING0/RING123`, `HW_PRE_REQ.DL1_MISS`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
- Dependencies/integration: complements larger thematic files by exposing events that do not fit cleanly into cache/pipeline/frontend buckets; can support OS/kernel-utilization or locking investigations.
- Risks/study notes: coverage is intentionally narrow, so absence of a related event here does not imply lack of Sandy Bridge support elsewhere. `LOCK_CYCLES.*` overlaps conceptually with lock events in `cache.json`.
