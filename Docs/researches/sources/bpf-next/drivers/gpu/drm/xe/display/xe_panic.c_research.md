# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_panic.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_panic.c`
Implements panic-path scanout buffer access for drm panic rendering. Important symbols are `struct intel_panic`, per-page mapping/unmapping helpers, `xe_panic_page_set_pixel()` with VRAM vs system-memory handling, and the exported `xe_display_panic_interface`; dependencies include DRM panic/cache APIs, intel framebuffer types, xe BOs, and resource cursors. Integration role is emergency rendering when normal mappings/locks are unavailable; risks are strict visibility limits for VRAM (`!xe_bo_is_visible_vram()` rejects setup) and the intentionally minimal, page-at-a-time mapping model.
