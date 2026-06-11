# Research: sources/bpf-next/arch/powerpc/mm/book3s32/hash_low.S

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s32/hash_low.S`
Implements 32-bit Book3S low-level hash-MMU assembly paths: `hash_page`, `add_hash_page`, `create_hpte`, and `flush_hash_pages`. It atomically updates Linux PTEs, derives VSID/API fields, probes primary/secondary PTEGs, and maintains `_PAGE_HASHPTE`, accessed, and dirty state; SMP builds serialize with `mmu_hash_lock`, while patch sites (`patch__hash_page_*`, `patch__flush_hash_*`) let C code rewrite hash-table base/size dependent instructions at boot. Dependencies are the page-table layout macros, `SPRG_THREAD`/segment registers, and `MMU_init_hw_patch()` in C; key risks are lock ordering and interrupt/MMU-off sections, plus subtle 32-bit vs `CONFIG_PTE_64BIT` differences when the flags word is used as the atomic lock target.
