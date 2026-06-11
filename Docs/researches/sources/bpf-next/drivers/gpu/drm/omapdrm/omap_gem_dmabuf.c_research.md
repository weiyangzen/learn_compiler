# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem_dmabuf.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem_dmabuf.c`
- Purpose: DMA-BUF export/import glue for OMAP GEM objects.
- Important symbols: `omap_dmabuf_ops`, `omap_gem_prime_export()`, `omap_gem_prime_import()`, and map/unmap helpers that delegate to `omap_gem_get_sg()`/`omap_gem_put_sg()`.
- Dependencies: Linux DMA-BUF core, DRM PRIME helpers, OMAP GEM helpers, attachment map/unmap APIs.
- Integration role: lets OMAP GEM buffers participate in cross-device buffer sharing. Self-import short-circuits to a GEM refcount bump when the exporting device is the same.
- Risks: `begin_cpu_access` rejects tiled buffers with `-ENOMEM`, which is semantically odd but intentional here; imported attachments are mapped with `DMA_TO_DEVICE`, so understanding bidirectional use requires checking callers elsewhere.
- Study notes: import path stores `obj->import_attach = attach` and leaves cleanup to GEM object teardown via PRIME helpers in `omap_gem_free_object()`.
