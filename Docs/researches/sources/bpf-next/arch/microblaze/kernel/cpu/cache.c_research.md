# Research: sources/bpf-next/arch/microblaze/kernel/cpu/cache.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/cpu/cache.c`
Implements MicroBlaze cache control via inline assembly and a runtime-selected `struct scache *mbc` dispatch table. Key pieces are the `CACHE_*` loop macros, MSR vs non-MSR enable/disable helpers, WB/WT model tables, and `microblaze_cache_init()` choosing behavior from `cpuinfo`/PVR flags; this integrates with DMA sync, signal trampolines, module finalization, and general cacheflush APIs. Risks are high: hardware-version quirks (`7.20.*` WB warning), subtle alignment/count math, and heavy dependence on exact cache/MSR semantics.
