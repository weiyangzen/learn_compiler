# Research: sources/bpf-next/arch/loongarch/include/asm/cacheflush.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cacheflush.h`
Defines cache and icache flush semantics for LoongArch. It exposes cache-property helpers over `struct cache_desc`, reports last-level line size from `boot_cpu_data`, makes most high-level flush hooks no-ops, and uses `ibar 0` for instruction hazard handling because I/D coherency is hardware-maintained. Integration spans text patching and MM/cache APIs; notable risk is `cpu_last_level_cache_line_size()` assuming at least one cache leaf is present.
