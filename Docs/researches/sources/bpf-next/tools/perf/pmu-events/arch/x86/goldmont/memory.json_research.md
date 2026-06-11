# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/memory.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/memory.json`
- Purpose: compact Goldmont memory-path exception table for memory-ordering machine clears and retired page-split accesses.
- Important symbols/configuration: `MACHINE_CLEARS.MEMORY_ORDERING` uses `EventCode 0xC3`, while `MISALIGN_MEM_REF.{LOAD_PAGE_SPLIT,STORE_PAGE_SPLIT}` share `EventCode 0x13` and are PEBS-capable.
- Dependencies: standard core PMU support plus PEBS for page-split sampling.
- Integration role: adds niche but high-value diagnostics for correctness/latency hazards not covered by normal cache-miss events: ordering-related pipeline clears and expensive page-boundary accesses.
- Risks: only page-split misalignment is represented here; line splits are elsewhere (`MEM_UOPS_RETIRED.SPLIT*` in `cache.json`). Users can conflate page-split penalties with general unaligned-access behavior.
- Study notes: use this file when cache/TLB data looks normal but memory instructions still incur abnormal penalties or clears.
