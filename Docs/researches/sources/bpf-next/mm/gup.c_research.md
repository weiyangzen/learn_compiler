# Research: sources/bpf-next/mm/gup.c

Source group: `group-003998-d2ae324aec4a`
Grouped report: `Docs/researches/groups/group-003998-d2ae324aec4a_research.md`

## `sources/bpf-next/mm/gup.c`
- Purpose: core `get_user_pages*()` / `pin_user_pages*()` implementation for translating user virtual addresses into pinned `struct page` / `struct folio` references, plus release helpers and prefault utilities.
- Important symbols: `try_grab_folio()` and `gup_put_folio()` implement the `FOLL_GET` vs `FOLL_PIN` refcount model; `__get_user_pages()` is the slow-path walker; `__get_user_pages_locked()` manages `mmap_lock` and retry semantics; `gup_fast()` / `gup_fast_fallback()` implement lockless fast GUP; `__gup_longterm_locked()` adds `FOLL_LONGTERM` migration handling; exported APIs include `get_user_pages*`, `pin_user_pages*`, `unpin_user_pages*`, `memfd_pin_folios()`, `fixup_user_fault()`, and `fault_in_*()`.
- Configuration gates: behavior is heavily split by `CONFIG_MMU`, `CONFIG_HAVE_GUP_FAST`, `CONFIG_MIGRATION`, `CONFIG_PGTABLE_HAS_HUGE_LEAVES`, `CONFIG_ELF_CORE`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SECRETMEM`, and `CONFIG_ARCH_HAS_PTE_SPECIAL`.
- Dependencies/integration: tightly coupled to page-table walking, `handle_mm_fault()`, folio APIs, dirty/accessed tracking, hugetlb/THP, shmem/memfd, migration, and arch hooks like `arch_make_folio_accessible()`. This is the MM entry point used by DMA, RDMA, filesystems, ptrace, core dumps, and prefault paths.
- Risks: semantics are subtle around `FOLL_PIN` vs `FOLL_GET`, zero-page special cases, long-term pin restrictions, writable file-backed mappings with dirty tracking, anonymous exclusivity (`PageAnonExclusive`), partial success returns, and lock-dropping retry paths (`FOLL_UNLOCKABLE`). Fast GUP depends on IRQ disabling, seqcount validation, and careful rechecks to avoid races with PTE changes or THP split/collapse.
- Study notes: read the file in layers: release helpers first, then slow-path page-table walkers (`follow_*`), then `__get_user_pages*`, then fast GUP, then long-term migration wrappers. The grouping helpers (`gup_folio_next`, `gup_folio_range_next`) explain why unpin paths operate per-folio instead of per-page.
