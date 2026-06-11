# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_initial_plane.c

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_initial_plane.c`
Purpose: reconstructs the firmware-programmed initial scanout plane into a GEM/VMA-backed framebuffer so DRM can inherit boot graphics. Key symbols: `initial_plane_phys()`, `initial_plane_vma()`, `i915_alloc_initial_plane_obj()`, `i915_initial_plane_setup()`, and exported `i915_display_initial_plane_interface`. Dependencies/integration: reads GGTT PTEs, chooses a memory region (`LMEM`, stolen-local, or stolen-system), preallocates a GEM object at the discovered physical offset, then pins/binds it for display takeover. Risks/study notes: correctness depends on firmware plane programming, GGTT PTE locality, tiling compatibility, and avoiding overlap when rebinding to low GGTT space; failure paths intentionally discard the initial FB rather than forcing fragile reuse.
