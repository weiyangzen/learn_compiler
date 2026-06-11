# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/virtual-memory.json

Source group: `group-004477-dfe50da62ef8`
Grouped report: `Docs/researches/groups/group-004477-dfe50da62ef8_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/cascadelakex/virtual-memory.json`
- Purpose: core PMU virtual-memory/TLB event definitions for Cascade Lake X, focused on DTLB/ITLB misses, page walks, EPT walks, and TLB flushes.
- Important symbols/config: events are structured by `EventCode` plus `UMask`, with `SampleAfterValue` hints for sampling defaults. `WALK_ACTIVE` variants add `CounterMask: "1"` while `WALK_PENDING` uses the same code/umask without that mask, encoding “at least one PMH busy” vs “count each busy PMH.”
- Dependencies/integration: depends on the core PMU event decoder and on perf honoring `CounterMask` and generic sampling metadata. EPT coverage is explicit via `EPT.WALK_PENDING`.
- Integration role: supplies standard perf aliases for diagnosing address-translation overhead, TLB hierarchy effectiveness (`STLB_HIT`), and flush activity.
- Risks: some semantics differ subtly despite identical `EventCode`/`UMask` pairs, so tooling or readers can misinterpret `*_WALK_ACTIVE` vs `*_WALK_PENDING`. The text also repeatedly notes Skylake-specific exclusions for EPT duration; that nuance matters when comparing walk events.
- Study notes: the file is cleanly grouped into load DTLB, store DTLB, EPT, ITLB, and flush events. The completed-walk-by-page-size variants are useful for distinguishing 4K vs huge-page behavior.
