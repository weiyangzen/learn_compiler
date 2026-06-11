# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/memory.json

Source group: `group-004505-2bf54da23371`
Grouped report: `Docs/researches/groups/group-004505-2bf54da23371_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/knightslanding/memory.json`
- Purpose: defines memory-topology-oriented `OFFCORE_RESPONSE` aliases for Knights Landing, especially DDR vs MCDRAM and local vs far responses.
- Important symbols/configuration: nearly every entry is `EventCode` `0xB7`, `UMask` `0x1`, plus `MSRIndex`/`MSRValue`. Families include `ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_PF_L2`, `ANY_READ`, `ANY_REQUEST`, `ANY_RFO`, `BUS_LOCKS`, `DEMAND_*`, `PARTIAL_*`, `PF_*`, and `UC_CODE_READS`. Response buckets include `DDR`, `DDR_FAR`, `DDR_NEAR`, `MCDRAM`, `MCDRAM_FAR`, `MCDRAM_NEAR`, and a few `NON_DRAM` cases. The file also adds `MACHINE_CLEARS.MEMORY_ORDERING`.
- Dependencies: depends on offcore-response MSR programming support and on the consumer honoring per-entry MSR restrictions such as `0x1a7`-only cases.
- Integration role: this is the memory-locality alias layer that complements `cache.json`. Where `cache.json` emphasizes tile/L2 source states, this file emphasizes whether responses came from DDR, MCDRAM, or non-DRAM space.
- Risks: the semantic buckets are not always pure. Several `*_MCDRAM_FAR` descriptions explicitly include “Other tile L2 hit far”, so names do not always map one-to-one to a physical memory device. Descriptions for some `PARTIAL_*` families also mention programming caveats that are not encoded as separate schema fields.
- Study notes: `DDR` vs `DDR_NEAR`/`DDR_FAR` and `MCDRAM` vs `MCDRAM_NEAR`/`MCDRAM_FAR` are the main locality splits. `NON_DRAM` appears only on selected families, so address-space coverage is not uniform across request types.
