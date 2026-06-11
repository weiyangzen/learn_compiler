# Research: sources/bpf-next/arch/mips/mm/sc-rm7k.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/sc-rm7k.c`
- Purpose: RM7000 secondary and tertiary cache management.
- Important symbols/config: fixed 256 KiB secondary cache, probed tertiary cache. `rm7k_sc_wback_inv()`/`rm7k_sc_inv()` flush L2 and optionally page-invalidate the tertiary cache; `run_uncached()` wrappers enable caches safely; `__probe_tcache()` discovers tertiary size by tag wraparound.
- Dependencies/integration: initializes `current_cpu_data.scache` and `tcache`, installs `rm7k_sc_ops`.
- Risks/study notes: probing and enablement depend on uncached execution and low-level tag operations; tertiary-cache presence/size is inferred, not enumerated.
