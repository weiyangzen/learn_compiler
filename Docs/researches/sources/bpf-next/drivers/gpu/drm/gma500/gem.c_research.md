# Research: sources/bpf-next/drivers/gpu/drm/gma500/gem.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/gem.c`
Purpose: GEM object implementation for GMA500, including creation, pin/unpin into GTT/MMU, dumb-buffer creation, mmap faulting, and stolen-memory resume support. Important symbols: `psb_gem_pin/unpin`, `psb_gem_create`, `psb_gem_dumb_create`, `psb_gem_fault`, `psb_gem_mm_init/fini/resume`, and internal repopulation helpers for stolen memory and pinned resources. Dependencies/integration: couples DRM GEM core with `psb_gtt_*`, `psb_mmu_*`, CPU cache attribute helpers, and stolen VRAM mapping. Risks/study notes: pinning increments `in_gart` as a refcount, mmap faults pin on first access and keep pinned, and resume repopulates GTT from live `resource`/`pages` state; locking correctness around `dma_resv` and `mmap_mutex` is critical.
