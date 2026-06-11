# Research: sources/bpf-next/mm/folio-compat.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/folio-compat.c`
Purpose: out-of-line compatibility wrappers from old `struct page *` APIs to folio-native implementations, reducing caller bloat during migration.

Important symbols/configuration:
- Simple wrappers include `unlock_page`, `end_page_writeback`, `wait_on_page_writeback`, `mark_page_accessed`, `set_page_writeback`, `set_page_dirty`, `clear_page_dirty_for_io`, `redirty_page_for_writepage`.
- `add_to_page_cache_lru()` forwards to `filemap_add_folio()`.
- `pagecache_get_page()` wraps `__filemap_get_folio()` and converts the returned folio to the relevant file page.

Dependencies/integration:
- Depends on folio APIs from page cache, writeback, dirtying, and reclaim/migration subsystems.
- Exported symbols preserve older page-based kernel interfaces while implementations move to folios.

Risks:
- Semantic mismatches can hide during migration: callers still think in pages while underlying objects may be multi-page folios.
- `pagecache_get_page()` returns `NULL` on any `ERR_PTR` from `__filemap_get_folio()`, collapsing error detail.

Study notes:
- This file is a migration shim, not new logic.
- Useful for identifying legacy page-based call sites that still need folio conversion.
