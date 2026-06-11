# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/virtual-memory.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/virtual-memory.json`
- Purpose: Emerald Rapids core virtual-memory PMU aliases for TLB miss behavior and hardware page walks for load, store, and instruction fetch paths.
- Important symbols/configuration: three event groups share the same pattern: `DTLB_LOAD_MISSES.*` on `EventCode 0x12`, `DTLB_STORE_MISSES.*` on `0x13`, and `ITLB_MISSES.*` on `0x11`. Common submodes are `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, page-size-specific `WALK_COMPLETED_*`, and `WALK_PENDING`. `CounterMask: "1"` is used only on `WALK_ACTIVE` variants to force cycle-style counting semantics. All entries carry `SampleAfterValue`.
- Dependencies: standard core PMU JSON schema only; no uncore units or MSR programming extras are present.
- Integration role: gives perf symbolic names for TLB/page-walk cost attribution, complementing cache/memory events when investigating latency due to translation misses.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` share the same `EventCode`/`UMask` in each family, so semantics depend on perf’s treatment of counter masks/derived meaning; readers must not assume they are interchangeable. Only ITLB page-size breakdown includes `2M_4M` and `4K`, not `1G`, unlike DTLB load/store groups.
- Study notes: the file is intentionally symmetrical. Compare load/store/ITLB sections side by side to understand which dimensions Intel exposes uniformly and which differ by access type.
