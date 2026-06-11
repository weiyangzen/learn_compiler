# Research: sources/bpf-next/arch/powerpc/mm/init-common.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/init-common.c`
- Purpose: shared MM initialization globals and helpers, including KUEP/KUAP boot parameters and pgtable slab-cache creation.
- Important symbols/config: exported addresses `memstart_addr`, `kernstart_addr`, `kernstart_virt_addr`; early params `nosmep`/`nosmap`; `setup_kup()`, `pgtable_cache_add()`, `pgtable_cache_init()`, `pgtable_cache[]`.
- Dependencies/integration: wired into early boot security setup and page-table allocator infrastructure used by later MM code and KVM HV.
- Risks: pgtable cache alignment is coupled to low-bit tagging for RCU-free batching; changing `MAX_PGTABLE_INDEX_SIZE` or cache sizing requires matching ctor/alignment logic.
- Study notes: despite the filename, this file is mostly “globals + cache factory”, not mapping logic.
