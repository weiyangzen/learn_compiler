# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/memory.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/memory.json`
Adds a narrow memory-specific set: `MACHINE_CLEARS.MEMORY_ORDERING` plus load/store page-split retire events under `MISALIGN_MEM_REF.*`. It complements `pipeline.json` machine-clear events and `virtual-memory.json` page-walk events; the main risk is misreading these as generic misalignment counters when they specifically describe retired page-boundary splits.
