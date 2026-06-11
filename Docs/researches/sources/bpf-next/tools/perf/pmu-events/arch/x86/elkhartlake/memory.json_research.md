# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/memory.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/memory.json`
- Purpose: memory-path event catalog for Elkhart Lake, especially offcore-response views of DRAM vs L3-miss behavior plus misalignment and memory-ordering clears.
- Important symbols/configuration: includes `MISALIGN_MEM_REF.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, and many `OCR.*` events parameterized by `MSRIndex`/`MSRValue`. Several names have both `DRAM` and `LOCAL_DRAM`, plus `L3_MISS` and `L3_MISS_LOCAL`.
- Dependencies/integration: depends on the same offcore-response filter schema as `cache.json`; works with cache/offcore families to classify misses beyond the LLC.
- Risks: there is visible aliasing/duplication where `DRAM` and `LOCAL_DRAM` or `L3_MISS` and `L3_MISS_LOCAL` carry identical encodings in this subset; consumers must treat them as semantic aliases, not independent signals. Deprecated `OCR.DEMAND_DATA_RD.*` entries must be mapped carefully.
- Study notes: this file extends the cache story from “LLC hit/miss” to “where the response came from,” but it stays within the expressiveness of offcore MSR filters rather than adding new counter hardware.
