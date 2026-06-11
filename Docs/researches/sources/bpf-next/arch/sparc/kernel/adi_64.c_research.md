# Research: sources/bpf-next/arch/sparc/kernel/adi_64.c

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/kernel/adi_64.c`
Purpose: SPARC64 ADI/SSM enablement and swapped-page tag preservation. Important symbols: global `adi_state`, `mdesc_adi_init()`, descriptor alloc/find/free helpers, `adi_save_tags()`, `adi_restore_tags()`, and `TAG_STORAGE_PAGES`; dependencies include machine-description parsing, MM context tag storage, PTE physical-address extraction, and ASI `ASI_MCD_REAL` loads/stores. Integration/risk/study: this bridges firmware-advertised ADI capability to per-page swap behavior; the allocation/hole-finding logic is intricate, uses `GFP_NOWAIT`, and intentionally disables ADI if tag width exceeds 4 bits.
