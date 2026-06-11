# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_framebuffer.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_framebuffer.c`
- Purpose: DRM mode_config/framebuffer helper initialization for the sun4i driver.
- Important symbols: `sun4i_de_atomic_check()`, `sun4i_de_mode_config_funcs`, `sun4i_de_mode_config_helpers`, `sun4i_framebuffer_init()`.
- Dependencies: DRM atomic helper check pipeline and GEM framebuffer creation.
- Integration role: installed by `sun4i_drv_bind()` after component binding; sets max dimensions, atomic check ordering, and uses runtime-PM-aware `drm_atomic_helper_commit_tail_rpm`.
- Risks: only helper-level logic here, but zpos normalization is explicitly part of atomic checking, so plane drivers depend on it.
- Study notes: max size is generous (`8192x8192`) compared with hardware-specific limits; actual acceptance is enforced deeper in plane/engine checks.
