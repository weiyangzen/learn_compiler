# Research: sources/bpf-next/drivers/gpu/drm/drm_gem_atomic_helper.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gem_atomic_helper.c`
- Purpose: atomic KMS helpers for GEM-backed framebuffers, mainly implicit fence propagation and shadow-plane state/mapping lifecycle.
- Important symbols/configuration: `drm_gem_plane_helper_prepare_fb()` collects per-plane reservation fences and chains them into `state->fence`; shadow-plane helpers include duplicate/destroy/reset functions plus `drm_gem_begin_shadow_fb_access()` / `drm_gem_end_shadow_fb_access()`. Simple-KMS wrappers forward to the same logic.
- Dependencies: atomic helpers, `dma_fence`/`dma_fence_chain`, framebuffer GEM helpers (`drm_gem_fb_get_obj()`, `drm_gem_fb_vmap()`), shadow-plane state types, and simple display pipe helpers.
- Integration role: drivers with GEM-backed planes can use this as their `prepare_fb` implementation; shadow-buffered drivers rely on it to create CPU mappings before commit-tail callbacks, avoiding `dma_buf_vmap()` in locking-forbidden contexts.
- Risks: explicit fencing semantics are intentionally privileged over implicit fencing when `state->fence` already exists; drivers expecting both may mis-synchronize. Shadow mappings are not copied across duplicate-state, so prepare/cleanup hooks must be paired correctly during atomic commits.
- Study notes: the fence logic switches usage from `DMA_RESV_USAGE_WRITE` to `DMA_RESV_USAGE_KERNEL` when an explicit fence is already attached. That detail explains how the helper avoids defeating explicit-sync workflows.
