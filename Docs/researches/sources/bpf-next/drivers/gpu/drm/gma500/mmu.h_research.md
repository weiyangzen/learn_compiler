# Research: sources/bpf-next/drivers/gpu/drm/gma500/mmu.h

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/mmu.h`
- Purpose: declares MMU driver/data structures and public MMU operations.
- Key symbols/config: `psb_mmu_driver` holds synchronization, flush state, default PD, clflush parameters, and backpointer to `drm_device`; `psb_mmu_pd`/`psb_mmu_pt` model page directories and page tables.
- Dependencies/integration/risks: included by core driver/private header; the comments document the intended lock hierarchy, which matters for reading `mmu.c`.
