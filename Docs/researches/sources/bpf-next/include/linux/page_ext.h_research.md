# Research: sources/bpf-next/include/linux/page_ext.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_ext.h`
- Optional per-page extension storage framework. It gives subsystems a place to attach auxiliary metadata to every page.
- Important symbols/config: `struct page_ext_operations`, `enum page_ext_flags`, `struct page_ext`, global sizing flags (`early_page_ext`, `page_ext_size`), lookup/get/put APIs, and iterator helpers/macros. Everything real is behind `CONFIG_PAGE_EXTENSION`.
- Dependencies/integration: backs features like page owner and page table check; sparsemem vs flatmem affects initialization and iteration fast paths.
- Risks/study notes: users must pair `page_ext_get()` with `page_ext_put()`. Iterator helpers require RCU read lock, and sparsemem can force slow-path section lookups when crossing section boundaries.
