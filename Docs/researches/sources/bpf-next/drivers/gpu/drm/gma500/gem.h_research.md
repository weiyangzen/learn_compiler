# Research: sources/bpf-next/drivers/gpu/drm/gma500/gem.h

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/gem.h`
Purpose: public GEM object definition and API declarations. Important symbols: `struct psb_gem_object` with GTT `resource`, `offset`, `in_gart`, `stolen`, `mmapping`, `pages`, plus `to_psb_gem_object()` and memory-management prototypes. Integration role: shared by display, fbdev, and GTT code to manipulate backing objects consistently.
