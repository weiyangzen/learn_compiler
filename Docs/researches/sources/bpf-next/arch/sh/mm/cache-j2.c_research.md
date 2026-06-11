# Research: sources/bpf-next/arch/sh/mm/cache-j2.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/cache-j2.c`
- Purpose: cache flush backend for J2 CPUs using per-CPU CCR MMIO registers.
- Important symbols: `j2_ccr_base`; flush helpers write `CACHE_ENABLE` with `ICACHE_FLUSH`/`DCACHE_FLUSH`; `j2_cache_init()` installs all local flush hooks.
- Dependencies/integration: selected by `boot_cpu_data.type == CPU_J2`.
- Risks/study notes: flush helpers iterate `for_each_possible_cpu`, not online CPUs, assuming mapped CCR space for all possible CPUs.
