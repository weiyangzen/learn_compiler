# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/virtual-memory.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/virtual-memory.json`
- Purpose: virtual-memory and translation-path event definitions for Ivy Bridge, covering DTLB/ITLB misses, STLB hits, page walks, EPT walk cycles, and TLB flushes.
- Important symbols/configuration: the key families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`; `WALK_DURATION` counters are cycle-based while `MISS_CAUSES_A_WALK` and `WALK_COMPLETED` are event counts.
- Dependencies: topdown memory/TLB metrics can estimate latency by combining STLB-hit proxies with page-walk duration counters.
- Integration role: these events bridge memory locality analysis and address-translation overhead, enabling perf to distinguish cache problems from translation problems.
- Risks: walk count and walk duration are different dimensions; formulas that compare them directly without normalization will be misleading.
- Study notes: the file is organized cleanly by load, store, instruction, and flush behavior; `EPT.WALK_CYCLES` is the standout virtualization-specific hook.
