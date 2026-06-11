# Research: sources/bpf-next/include/linux/page-flags.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page-flags.h`
- Main page/folio flag API and policy header. It defines `enum pageflags`, compound-page metadata handling, page-type tagging, and a large macro-generated accessor surface for page and folio state bits.
- Important symbols/config: `compound_head()` machinery, `page_folio()`, `folio_page()`, the `PAGEFLAG`/`FOLIO_FLAG` families, state helpers like `folio_test_uptodate()`, `folio_mark_uptodate()`, `PageHuge()`, page-type enums (`PGTY_*`), and free/prep flag masks. Many behaviors vary with `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_MEMORY_FAILURE`, `CONFIG_MMU`, `CONFIG_SWAP`, `CONFIG_KSM`, and more.
- Dependencies/integration: central to MM, filesystems, swap, migration, compaction, buddy allocator, and hugetlb/folio code. It also coordinates with `page-flags-layout.h`, `page_ext`, and arch/debug options.
- Risks/study notes: this is packed with policy distinctions (`PF_HEAD`, `PF_NO_TAIL`, `PF_SECOND`, etc.); using the wrong accessor on head/tail/typed pages is a correctness bug. Barriers around `PG_uptodate` are explicitly documented and are easy to overlook. Page-type bits reuse `page_type` rather than `flags`, so typed-page users must not mix those domains casually.
