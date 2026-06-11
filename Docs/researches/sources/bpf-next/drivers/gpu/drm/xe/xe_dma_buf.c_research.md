# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_dma_buf.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dma_buf.c`
Purpose: implements PRIME dma-buf export/import for Xe GEM BOs, including attachment policy, pin/migration behavior, SG-table mapping, CPU access migration, and import object construction. Important symbols: `xe_dmabuf_ops`, `xe_gem_prime_export()`, `xe_gem_prime_import()`, `xe_dma_buf_attach_ops`, `xe_dma_buf_init_obj()`, `xe_dma_buf_move_notify()`. Dependencies/integration: ties DRM GEM/TTM objects to dma-buf core, uses Xe BO migration/validation/pinning, runtime PM refs on attach/detach, VRAM SG helpers, GPUVM reservation-object allocation, and optional KUnit hooks. Risks/study notes: export rejects VM-backed, purgeable, or purged BOs; import has subtle ownership rules where `xe_dma_buf_init_obj()` consumes `storage` on both success and failure; `begin_cpu_access()` intentionally returns `0` even if migration failed, so CPU access may proceed from suboptimal placement; peer-to-peer policy can force fallback migration to `XE_PL_TT`.
