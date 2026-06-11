# Research: sources/bpf-next/include/drm/drm_fb_dma_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fb_dma_helper.h`
Declares DMA-framebuffer helpers that derive GEM DMA objects/addresses from framebuffer and plane state, handle non-coherent sync, and populate scanout buffers. It depends on framebuffers, planes, plane state, scanout buffer types, and DMA-address-capable GEM objects. Integration role is the framebuffer-side companion to GEM DMA helpers for scanout drivers using DMA-backed memory. Risk is cache coherency and plane/FB plane-index correctness.
