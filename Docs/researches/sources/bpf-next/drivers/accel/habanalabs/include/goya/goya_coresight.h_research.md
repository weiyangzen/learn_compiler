# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_coresight.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_coresight.h`
- Purpose: static index enums for Goya debug/trace hardware blocks: STM, ETF, funnel, bus monitor, and SPMU.
- Important symbols: `enum goya_debug_*_regs_index` families define dense ordinal IDs with `*_FIRST`/`*_LAST` sentinels; names encode traced units such as DMA channels, MME blocks, TPCs, PCIe, PSOC, MMU.
- Dependencies/integration: header-only mapping layer likely consumed by debug/coresight code that keeps register tables indexed by these enums.
- Risks/study notes: correctness depends on external tables staying in exact enum order; no explicit counts beyond `LAST`, so insertions can silently break index-to-register mappings.
