# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/virtual-memory.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/virtual-memory.json`
- Purpose: Panther Lake TLB/page-walk event catalog covering load, store, and instruction-side translation behavior plus one load-blocked-on-DTLB event.
- Important fields: same raw PMU schema as other event files, with strong `Unit` split between `cpu_atom` and `cpu_core`. Core entries often use different `EventCode` values (`0x11`/`0x12`/`0x13`) than atom entries (`0x08`/`0x49`/`0x85`) for similarly named events.
- Notable symbol groups: `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `LD_BLOCKS.DTLB_MISS`. Each group includes `MISS_CAUSED_WALK`, `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, size-specific walk completions, and `WALK_PENDING`.
- Dependencies/configuration: `CounterMask: "1"` on `WALK_ACTIVE` indicates cycle-threshold style counting; `PublicDescription` often clarifies whether counts are cycles, outstanding walks per cycle, or completed walks.
- Integration role: translation-focused PMU metadata for Panther Lake, likely feeding perf’s virtual-memory/TLB event namespace under this architecture directory.
- Risks: same event names across core/atom map to different raw encodings; `WALK_ACTIVE` and `WALK_PENDING` are easy to misread because one is thresholded cycles and the other is occupancy-style accumulation; page-size-specific events exist only for some units.
- Study notes: distinguish edge/count semantics carefully. `STLB_HIT` means no walk started; `MISS_CAUSED_WALK` marks walk initiation; `WALK_COMPLETED*` marks finished translations; `WALK_PENDING` is occupancy, useful for latency pressure rather than miss counts.
