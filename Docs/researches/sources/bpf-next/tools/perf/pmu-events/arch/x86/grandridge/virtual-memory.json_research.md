# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/virtual-memory.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/virtual-memory.json`
- Purpose: Core PMU events for Grand Ridge virtual-memory and TLB behavior: DTLB load/store misses, ITLB misses, walk completion/pending state, STLB hits, and a load-head stall signal tied to DTLB miss retirement blocking.
- Important symbols/config: Uses only core-level fields (`Counter`, `EventCode`, `UMask`, `SampleAfterValue`) with no `Unit`, unlike uncore files. Families are highly regular: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, plus `LD_HEAD.DTLB_MISS_AT_RET`.
- Dependencies/integration: Feeds perf’s architectural/core PMU event list rather than named uncore devices. The provided `SampleAfterValue` hints these events are intended for sampling as well as counting.
- Risks/study notes: The descriptions distinguish “walk completed” from “walk pending” carefully; users can misuse these if they interpret occupancy-like pending counts as event counts. There is also minor inconsistency in `SampleAfterValue` magnitudes across similar events, worth checking if sample defaults are curated or accidental.
