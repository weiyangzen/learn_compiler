# Research: sources/bpf-next/drivers/gpu/drm/drm_gem_framebuffer_helper.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem_framebuffer_helper.c`
- Purpose: helper layer for plain `drm_framebuffer` objects backed by `drm_gem_object`, including creation/validation, handle creation, CPU-access helpers, vmap helpers, and AFBC size validation.
- Important symbols/configuration: `drm_gem_fb_get_obj()`, `drm_gem_fb_init_with_funcs()`, `drm_gem_fb_create[_with_funcs|_with_dirty]()`, `drm_gem_fb_vmap()` / `vunmap()`, `drm_gem_fb_begin_cpu_access()` / `end_cpu_access()`, and `drm_gem_fb_afbc_init()`. Default framebuffer funcs include plain destroy/create-handle and an optional `dirty` callback via `drm_atomic_helper_dirtyfb`.
- Dependencies: DRM format info/mode helpers, GEM object lookup/put, modeset helper validation, dma-buf CPU-access APIs for imported buffers, and AFBC format modifier constants.
- Integration role: common ADDFB2 path for drivers that do not subclass framebuffer heavily; also used by atomic/shadow helpers to map framebuffer planes into kernel space.
- Risks: size validation is generic and only checks minimum plane span from pitch/offset/plane geometry, so driver-specific alignment/modifier requirements must be enforced before or around these helpers. Imported dma-buf CPU access must be correctly bracketed or cache coherency may break.
- Study notes: AFBC validation computes encoded buffer size from modifier block size and layout flags, not from simple linear pitch rules. `drm_gem_fb_vmap()` returns both raw mappings and offset-adjusted data pointers, which matters for nonzero plane offsets.
