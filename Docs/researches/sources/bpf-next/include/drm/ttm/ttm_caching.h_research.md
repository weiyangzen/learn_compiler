# Research: sources/bpf-next/include/drm/ttm/ttm_caching.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_caching.h`
Defines TTM’s three CPU caching modes (`ttm_uncached`, `ttm_write_combined`, `ttm_cached`) and the `ttm_prot_from_caching()` helper. It depends on page-table types and integrates into page allocation, IO mapping, and mmap protection setup; the main study point is that `ttm_cached` is only safe when devices snoop CPU caches, which is an external hardware contract not enforced here.
