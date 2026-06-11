# Research: sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.h

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.h`
- Purpose and role: public API/constants for Kona secure monitor services.
- Key symbols/config: `SSAPI_ENABLE_L2_CACHE`, `SEC_ROM_RET_OK`, `SEC_EXIT_NORMAL`, init and call prototypes.
- Dependencies, risks, study notes: service ID values are firmware ABI; currently used by `kona_l2_cache.c`.
