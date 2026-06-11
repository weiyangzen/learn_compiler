# Research: sources/bpf-next/drivers/gpu/drm/tegra/fb.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/fb.c`
- Purpose: Tegra DRM framebuffer helpers: map GEM planes to Tegra BOs, decode NVIDIA modifiers into Tegra tiling metadata, allocate/init `drm_framebuffer`, and validate user-created framebuffers.
- Important symbols: `tegra_fb_get_plane()`, `tegra_fb_is_bottom_up()`, `tegra_fb_get_tiling()`, `tegra_fb_alloc()`, `tegra_fb_create()`.
- Dependencies/integration: uses DRM GEM framebuffer helpers, Tegra BO types/flags from `gem.h`, and NVIDIA DRM format modifiers. `tegra_fb_get_tiling()` feeds later plane programming in display code.
- Risks/study notes: `tegra_fb_create()` validates plane size from pitch/height/offset math but does not visibly guard integer overflow in the intermediate `size` calculation. Modifier support is strict; unknown modifiers are rejected with `-EINVAL`.
