# Research: sources/bpf-next/arch/arm/mach-bcm/kona_l2_cache.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/kona_l2_cache.c`
- Purpose and role: enables Broadcom Kona L2 cache through secure monitor, then initializes Linux `l2x0`.
- Key symbols/config: `kona_l2_cache_init()`, `bcm_kona_smc_init()`, `bcm_kona_smc(SSAPI_ENABLE_L2_CACHE, ...)`, `l2x0_of_init(0, ~0)`.
- Dependencies, risks, study notes: secure monitor must turn L2 on before Linux attaches to it. Failure paths are soft and log-only, so cache setup can silently degrade performance without blocking boot.
