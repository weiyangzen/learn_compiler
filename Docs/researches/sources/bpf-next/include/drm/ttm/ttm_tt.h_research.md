# Research: sources/bpf-next/include/drm/ttm/ttm_tt.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_tt.h`
Defines the translation-table page backing object `ttm_tt`, its flag model, swap/backup state, SG/DMA arrays, populate/unpopulate/swap/restore APIs, TT kmap iterators, and optional AGP helpers. It depends on `pagemap`, caching, and TTM iterator types, and integrates as the system-memory backing for non-fixed BOs; risks are dense flag semantics (`EXTERNAL`, `EXTERNAL_MAPPABLE`, `SWAPPED`, `BACKED_UP`, `PRIV_POPULATED`) and the fact that external-backed TTs deliberately disable assumptions that normal TTM code often relies on.
