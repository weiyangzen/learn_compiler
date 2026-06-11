# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.c`
- Purpose: exposes guest primary/cursor framebuffers as dma-bufs by creating proxy GEM objects backed by guest GGTT pages.
- Important symbols/config: proxy GEM ops `intel_vgpu_gem_ops`; page population via `vgpu_gem_get_pages()` reading GGTT PTEs; framebuffer discovery in `vgpu_get_plane_info()`; external APIs `intel_vgpu_query_plane()`, `intel_vgpu_get_dmabuf()`, `intel_vgpu_dmabuf_cleanup()`.
- Dependencies/integration: uses VFIO gfx plane ABI, dma-buf export, i915 GEM prime helpers, guest DMA pin/unmap helpers, display plane decoders, and per-vGPU idr/list bookkeeping. It is the display-sharing path for mediated device consumers.
- Risks/study notes: lifetime management is delicate (`kref`, `initref`, dma-buf release callback, orphan cleanup); guest pages are pinned/unmapped per sg entry; only primary and cursor planes are handled here; framebuffer validity requires page alignment and GGTT range checks before export.
