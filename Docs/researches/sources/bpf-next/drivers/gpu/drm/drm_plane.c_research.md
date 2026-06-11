# Research: sources/bpf-next/drivers/gpu/drm/drm_plane.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_plane.c`
- Purpose: core DRM plane object lifecycle, legacy/atomic plane IOCTL plumbing, format/modifier advertisement, and standardized plane properties.
- Important symbols: initialization path `__drm_universal_plane_init()` plus `drm_universal_plane_init()` / managed allocators; IOCTL handlers `drm_mode_getplane_res()`, `drm_mode_getplane()`, `drm_mode_setplane()`, cursor helpers, and `drm_mode_page_flip_ioctl()`; property helpers for damage clips, scaling filter, size hints, hotspot, and color pipeline.
- Dependencies/configuration: depends on mode-setting core, property blobs, framebuffer lookup/refcounting, leases, atomic vs legacy modeset paths, and driver callbacks in `drm_plane_funcs`. Modifier blobs rely on `drm_format_modifier_blob`.
- Integration role: this is the central plane API surface consumed by drivers and exposed to userspace; it mediates plane registration, property exposure, cursor emulation on cursor planes, and legacy page flips through primary planes.
- Risks: many code paths must support both legacy non-atomic and atomic drivers; page-flip path mixes event reservation, vblank targeting, and old/new fb refcount transitions; `plane_list` is treated as static, so runtime removal assumptions are limited.
- Study notes: format support is split between declared arrays and optional driver `format_mod_supported()` callbacks; legacy cursor IOCTL transparently routes to universal cursor planes when present and can propagate hotspot state into plane state.
