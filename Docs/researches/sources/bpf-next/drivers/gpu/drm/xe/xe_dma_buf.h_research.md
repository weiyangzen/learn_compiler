# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_dma_buf.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dma_buf.h`
Purpose: PRIME import/export API declarations. Important symbols: `xe_gem_prime_export()`, `xe_gem_prime_import()`. Dependencies/integration: included by GEM/DRM glue. Risks/study notes: interface is intentionally thin; semantics are defined entirely in the `.c`.
