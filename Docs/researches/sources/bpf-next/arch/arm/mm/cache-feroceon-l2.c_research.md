# Research: sources/bpf-next/arch/arm/mm/cache-feroceon-l2.c

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-feroceon-l2.c`
Implements Marvell Feroceon outer L2 cache support using CP15 register operations, including by-range clean/invalidate/flush routines and runtime enabling/disabling of L1 caches around L2 enablement. Important symbols are `outer_cache.*` assignments in `feroceon_l2_init`, `l2_wt_override`, highmem-aware VA mapping helpers for physical-address-based requests, and DT init via `"marvell,kirkwood-cache"` / `"marvell,feroceon-cache"`. It integrates as the `CACHE_FEROCEON_L2` outer-cache provider and optionally programs write-through mode for Kirkwood. Risks/study notes: range ops cannot cross page boundaries and stall the CPU, so the chunking logic is important; initialization assumes safe manipulation of CP15/L1 state early in boot.
