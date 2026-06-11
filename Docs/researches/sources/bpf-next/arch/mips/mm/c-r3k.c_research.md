# Research: sources/bpf-next/arch/mips/mm/c-r3k.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/mm/c-r3k.c`
- Purpose: R2000/R3000-era cache probing and flush implementation.
- Important symbols: `r3k_cache_size()`, `r3k_cache_lsize()`, `r3k_probe_cache()`, `r3k_flush_{i,d}cache_range()`, `r3k_cache_init()`.
- Dependencies/integration: installs legacy cache handlers into the global cache-op pointers; uses direct CP0 status manipulation to isolate caches.
- Risks: heavy use of raw KSEG0 accesses and inline assembly assumes old cache topology. Several higher-level hooks are empty/no-op, reflecting limited hardware capability or requirements.
- Study notes: `r3k___flush_cache_all()` performs real flush; `flush_cache_all` itself is a no-op.
