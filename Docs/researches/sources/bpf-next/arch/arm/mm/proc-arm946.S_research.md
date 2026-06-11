# Research: sources/bpf-next/arch/arm/mm/proc-arm946.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm946.S`
- Purpose: ARM946E-S noMMU backend, similar to ARM940 but with configurable D-cache size and v5TE metadata.
- Key symbols/config: `CACHE_DSIZE` from `CONFIG_CPU_DCACHE_SIZE`, derived `CACHE_DENTRIES`, `__arm946_setup` programs MPU regions and access permissions for RAM/FLASH/default.
- Dependencies/integration: Uses `nommu_early_abort`, `legacy_pabort`, `arm946_cache_fns`, and shared MPU region helper macros from `proc-macros.S`.
- Risks/study notes: Cache loops depend on `CONFIG_CPU_DCACHE_SIZE`; a wrong Kconfig value would break maintenance. Permission setup is more explicit than ARM940 and worth tracing if user/kernel access bugs appear.
