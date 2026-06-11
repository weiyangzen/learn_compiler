# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/virtual-memory.json

Source group: `group-004502-a842c485e8e1`
Grouped report: `Docs/researches/groups/group-004502-a842c485e8e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/virtual-memory.json`
- Purpose: exposes core PMU events for TLB behavior and page walks on Ivytown: DTLB load/store misses, ITLB misses, EPT walks, and TLB flushes.
- Important symbols/configuration: event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, and `TLB_FLUSH.*`. Most entries include `SampleAfterValue`, showing they are intended to be sampling-friendly defaults in perf.
- Dependencies/integration: uses standard core PMU encodings (`EventCode`/`UMask`) rather than uncore `Unit` tags. These events plug directly into perf’s generic x86 event machinery and later into topdown-like metrics that estimate TLB costs.
- Integration role: supports virtual-memory performance diagnosis, especially distinguishing STLB hits from true page walks and separating load, store, and instruction-side misses.
- Risks: there are semantic aliases: `DTLB_LOAD_MISSES.DEMAND_LD_WALK_COMPLETED` and `DTLB_LOAD_MISSES.WALK_COMPLETED` share encoding, as do the corresponding `*_WALK_DURATION` pairs. Tooling should not assume unique encodings map to unique semantics.
- Study notes: the useful mental model is “L1 TLB miss but STLB hit” versus “full walk” versus “walk duration”. `EPT.WALK_CYCLES` is the virtualization-specific hook and should be read separately from guest-visible TLB events.
