# Research: sources/bpf-next/drivers/gpu/drm/gma500/gtt.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/gtt.c`
Purpose: GTT allocator and page-table programming layer. Important symbols: `psb_gtt_allocate_resource`, `psb_gtt_mask_pte`, `psb_gtt_insert_pages/remove_pages`, enable/disable/clear routines, PCI BAR/range discovery in `psb_gtt_init_ranges`, and lifecycle functions `psb_gtt_init/fini/resume`. Dependencies/integration: underpinning for GEM pinning and stolen-memory setup; uses PCI config, MMIO to the GTT table, and a scratch page for unmapped regions. Risks/study notes: range setup contains CDV-specific BAR “fudging” when firmware omits resources, GTT state restoration assumes stable GTT size across resume, and resource offsets are relative to `gtt_mem`.
