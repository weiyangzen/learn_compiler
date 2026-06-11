# Research: sources/bpf-next/arch/s390/kernel/skey.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/skey.c`
Purpose: initializes storage keys for registered memory regions so code running with non-default access keys can safely access them.

- `load_real_address()` wraps the `lra` instruction to translate a virtual address to a real address.
- `__skey_regions_initialize()` iterates from `__skey_region_start` to `__skey_region_end`, rounds each region start down to a page, translates each page to a real address, and writes `PAGE_DEFAULT_KEY` with `page_set_storage_key(real, ..., 1)`.
- Completion is published through `skey_regions_initialized`, with an explicit `barrier()` before `WRITE_ONCE(...)`.
- Integration role: one-time bring-up for memory regions tagged elsewhere as requiring storage-key normalization.
- Risks: assumes all registered virtual pages are LRA-translatable at init time; incorrect region bounds would apply storage keys to the wrong physical pages.
