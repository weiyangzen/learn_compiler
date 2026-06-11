# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_display.c`
- Purpose: top-level display/KMS glue: mode config setup, framebuffer validation/creation, vblank/scanoutpos hooks, hotplug work, ACPI probe handling, display init/fini/suspend/resume, and dumb-buffer creation.
- Important symbols/config: `nouveau_framebuffer_new()`, `nouveau_display_create/init/fini/destroy`, `nouveau_display_hpd_work`, `nouveau_display_vblank_enable/disable`, `nouveau_display_scanoutpos()`, `nouveau_display_dumb_create()`. Property creation builds underscan/dithering/procamp enums/ranges by display generation.
- Dependencies/integration: depends on DRM KMS helpers, NVIF display/head methods, format modifiers/tile helpers, connector HPD state, and generation-specific backends `nv04_display_create` / `nv50_display_create`.
- Risks/study notes: framebuffer validation is ABI-relevant because it enforces modifier/tile compatibility and plane bounds against BO size. Hotplug handling mixes runtime PM, epoch counters, MST exclusion, and deferred work. Study path: framebuffer path, property creation, HPD work, then create/init lifecycle.
