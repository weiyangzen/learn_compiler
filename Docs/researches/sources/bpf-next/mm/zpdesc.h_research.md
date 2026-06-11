# Research: sources/bpf-next/mm/zpdesc.h

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/mm/zpdesc.h`
- Purpose: defines `struct zpdesc`, a zsmalloc descriptor that overlays selected `struct page` fields, plus conversion/locking helpers like `zpdesc_page()`, `zpdesc_folio()`, `page_zpdesc()`, `zpdesc_lock()`, and `__zpdesc_set_zsmalloc()`.
- Integration: this is the ABI bridge that lets zsmalloc treat backing folios/pages as pool descriptors while still calling generic MM/folio APIs; static layout checks (`ZPDESC_MATCH`, `static_assert(sizeof...)`) enforce binary compatibility with `struct page`.
- Risks/study notes: extremely layout-fragile by design; comments explicitly warn not to expand into `memcg_data` overlap; `first_obj_offset` only has 24 usable bits, with upper bits reserved for `PGTY_zsmalloc`.
