# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_agp_backend.c

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_agp_backend.c`
AGP-specific `ttm_tt` backend that allocates AGP memory, binds TTM pages into it, and tears the backend down. The central pieces are `struct ttm_agp_backend`, `ttm_agp_bind()`, `ttm_agp_unbind()`, `ttm_agp_is_bound()`, `ttm_agp_destroy()`, and `ttm_agp_tt_create()`, with `ttm_glob.dummy_read_page` used to fill sparse page slots. It integrates old AGP plumbing with generic TTM TT objects; visible risk is the asymmetric unbind path that returns after `agp_unbind_memory()` without freeing `agp_memory`, so destruction relies on external semantics and is worth re-reading carefully.
