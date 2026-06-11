# Research: sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/extended.json

Source group: `group-004456-dfbff9d613f4`
Grouped report: `Docs/researches/groups/group-004456-dfbff9d613f4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/s390/cf_z196/extended.json`
- Purpose and symbols: z196 extended event catalog focused on TLB activity and cache-source attribution across L2/L3/L4/memory, with symbols like `DTLB1_MISSES`, `TLB2_PTE_WRITES`, `L1D_ONCHIP_L3_SOURCED_WRITES`, and `L1I_OFFBOOK_L4_SOURCED_WRITES`.
- Dependencies and integration: This is the family-specific expansion layer above `basic.json`; downstream metrics must use these older z196 names rather than z17’s `DCW_*`/`ITLB2_*` vocabulary.
- Risks and study notes: The source-location naming model differs materially from z17, so metric portability across s390 generations is low. The event code space has gaps, which suggests hardware-defined numbering rather than dense logical ordering.
