# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_tt.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_tt.c`
- Purpose: translation-table object management: creation, page-directory allocation, populate/unpopulate, swap in/out, backup/restore, and TT page-limit accounting.
- Key symbols: `ttm_tt_create`, `ttm_tt_init/fini`, `ttm_sg_tt_init`, `ttm_tt_populate/unpopulate`, `ttm_tt_swapin/swapout`, `ttm_tt_backup/restore`, `ttm_tt_setup_backup`, kmap iterator init for TT pages.
- Dependencies/integration: delegates object-specific creation/destruction/population to `bdev->funcs`; uses `ttm_pool`, shmem swap storage, backup helpers, module params `pages_limit` and `dma32_pages_limit`, and debugfs shrink testing.
- Risks: global page counters are updated before allocation and rolled back on failure; swap/backup flags must stay coherent; external/external-mappable semantics are enforced partly by WARNs, not full validation.
