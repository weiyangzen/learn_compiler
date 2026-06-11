# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/others.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/others.json`
- Purpose: small supplemental POWER10 raw-event catalog for miscellaneous events not grouped into the larger pipeline/PMC files.
- Important symbols/config: entries use `EventCode`, `EventName`, and `BriefDescription`; codes are hex strings with inconsistent width/padding.
- Dependencies: standalone raw PMU names such as `PM_ADJUNCT_CYC`, `PM_INST_DISP`, `PM_LD_DEMAND_MISS_L1`, `PM_NO_FETCH_IBUF_FULL_CYC`.
- Integration role: fills holes in the core event namespace that derived metrics may reference, especially state-qualified execution, alignment, and frontend-pressure events.
- Risks: sparse coverage means category boundaries are loose; consumers must merge this with sibling files to get a complete POWER10 event set. The mixed hex formatting can create churn in generators or diffs.
- Study notes: notable content includes adjunct-state accounting, 256-bit load finish events by port, unaligned load/store finish events, a strided-prefetch confirmation event, and fetch blockage from full instruction buffers.
