# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/virtual-memory.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/virtual-memory.json`
Covers Goldmont translation and page-walk events: `ITLB.MISS`, `MEM_UOPS_RETIRED.DTLB_MISS*`, and `PAGE_WALKS.*` cycle counters. `Data_LA` and `PEBS` make the `MEM_UOPS_RETIRED.*` entries special, and the file complements `pipeline.json`’s generic memory-uop family; study carefully that `PAGE_WALKS.*` are duration-style cycle events, while DTLB-miss retire events can coalesce multiple accesses to the same page.
