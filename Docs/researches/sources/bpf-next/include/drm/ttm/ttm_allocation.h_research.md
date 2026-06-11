# Research: sources/bpf-next/include/drm/ttm/ttm_allocation.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_allocation.h`
Small TTM configuration header defining bit-packed allocation/pool flags: beneficial order in low 8 bits, DMA coherent, DMA32, and ENOSPC propagation. It integrates into TTM pool/device initialization and depends only on standard bit macros; the study note is that flags and order share one integer, so callers must encode/decode carefully.
