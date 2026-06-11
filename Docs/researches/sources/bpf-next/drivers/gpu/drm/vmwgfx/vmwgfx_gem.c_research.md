# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gem.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gem.c`
- Purpose: GEM/TTM glue for vmwgfx BO-backed objects, including GEM object funcs, PRIME import/export helpers, dumb dmabuf object creation, and a debugfs dump of GEM objects per DRM file.
- Important symbols/configuration: `vmw_gem_object_funcs` wires vmwgfx BO behavior into DRM GEM; pin/unpin maps directly to `vmw_bo_pin_reserved()`. Allocation defaults depend on `dev_priv->has_mob`: SYS domain when MOBs exist, otherwise VRAM. PRIME import uses `ttm_bo_type_sg` with shared reservation (`keep_resv = true`).
- Dependencies: TTM GEM helpers (`drm_gem_ttm_*`), dma-buf vmap/mmap/export paths, vmwgfx BO creation/dirty/pin helpers, DRM file object tracking, and debugfs/seq_file.
- Integration role: this is the BO-facing userspace object layer. KMS framebuffer creation and other DRM userspace interfaces rely on GEM handles created here; PRIME import converts foreign dma-bufs into vmwgfx BOs with compatible reservation semantics.
- Risks: `vmw_bo_print_info()` has a duplicated `case VMW_PL_SYSTEM` label in the visible switch, which looks suspicious and may be a bug or transcription artifact; imported-object mmap/vmap paths must reset/validate `vm_area_struct` and `iosys_map` carefully; pin helpers assume reservation discipline is already satisfied.
- Study notes: the most relevant paths are `vmw_gem_object_create_with_handle()`, `vmw_prime_import_sg_table()`, and `vmw_gem_object_create_ioctl()`. For display interactions, note that KMS later turns these GEM handles back into `vmw_bo` objects and may attach dirty tracking.
