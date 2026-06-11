# Research: sources/bpf-next/rust/kernel/page.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/page.rs`
- Purpose: safe-ish ownership wrapper for single-page allocation plus borrowed-page views for vmalloc-backed pages, with helper APIs for mapping and bounded raw access.
- Important symbols: `PAGE_SHIFT`, `PAGE_SIZE`, `PAGE_MASK`, `page_align`, owning `Page`, non-owning `BorrowedPage<'a>`, trait `AsPageIter`, and raw I/O helpers `read_raw`, `write_raw`, `fill_zero_raw`, `copy_from_user_slice_raw`.
- Dependencies/integration: wraps `alloc_pages`/`__free_pages`, `kmap_local_page`/`kunmap_local`, page metadata helpers, and `UserSliceReader`. The closure-based mapping helpers centralize local-map lifetime handling.
- Risks: all read/write/zero/user-copy methods are `unsafe` because callers must prevent races on the underlying page. Bounds are checked, but aliasing and thread-local mapping rules still matter. `BorrowedPage` uses `ManuallyDrop<Page>` specifically to avoid freeing a page it does not own.
- Study notes: `with_pointer_into_page` is the key guardrail; it validates `offset + len <= PAGE_SIZE` before mapping. `BorrowedPage` is meant for page-like memory owned elsewhere, such as `VBox`/vmalloc iterators.
