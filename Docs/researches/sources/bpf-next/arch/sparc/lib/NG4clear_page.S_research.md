# Research: sources/bpf-next/arch/sparc/lib/NG4clear_page.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NG4clear_page.S`
Implements `NG4clear_page` and `NG4clear_user_page` using two `stxa` block-init MRU stores per 64-byte line across `PAGE_SIZE`. Dependencies are `asm/asi.h` and `asm/page.h`; integration role is the Niagara-4 page clear primitive used by runtime patching. Risk is mostly memory-ordering dependence on the final `membar #StoreLoad|#StoreStore`.
