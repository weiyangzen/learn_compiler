# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_prime.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_prime.c`
Implements PRIME/dma-buf interop for Nouveau GEM objects. It converts TTM pages to SG tables, imports foreign dma-bufs into GART-backed Nouveau BOs sharing the exporter’s reservation object, pins/unpins imported buffers, and exports shareable BOs after `ttm_bo_setup_export()`.

Dependencies are dma-buf, DRM PRIME helpers, TTM, and Nouveau BO/GEM logic. Integration role: standard cross-device buffer sharing path parallel to normal GEM allocation.

Risks/study notes: `nvbo->no_share` blocks export with `-EPERM`, matching the “no share” GEM domain semantics. Import path always allocates GART-backed memory, so imported buffers are not mirrored as VRAM objects here.
