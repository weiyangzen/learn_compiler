# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/recommended.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/recommended.json`
Provides a curated arm64 “recommended” event table using explicit raw `EventCode` values and stable `EventName`s for cache, TLB, bus, memory, exception, speculative, and L3 activity. Important configuration is the direct mapping from event names to architecture-recommended numeric encodings, with short and long descriptions meant for user-facing `perf list` output. Dependencies are the arm64 PMU architectural encoding contract rather than any vendor file. Integration role is baseline cross-CPU event naming for systems that implement the recommended arm64 event numbers. Risk is portability: “recommended” does not guarantee every implementation supports every event or that semantics are perfectly identical. Study note: many names here mirror names reused by T410 files, which is how vendor trees layer extra events on top of a common base.
