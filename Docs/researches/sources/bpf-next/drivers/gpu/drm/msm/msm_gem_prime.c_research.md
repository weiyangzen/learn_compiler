# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem_prime.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_prime.c`
- Purpose: PRIME dma-buf import/export glue for MSM GEM objects.
- Important symbols: `msm_gem_prime_get_sg_table()`, `msm_gem_prime_vmap/vunmap()`, custom dma-buf ops `msm_gem_prime_dmabuf_ops`, `msm_gem_prime_import()`, `msm_gem_prime_import_sg_table()`, `msm_gem_prime_export()`, and `msm_gem_prime_pin/unpin()`.
- Dependencies: DRM PRIME helpers, dma-buf core, and MSM GEM pin/vmap helpers.
- Integration role: allows GEM buffers to cross driver boundaries while preserving MSM-specific restrictions like `MSM_BO_NO_SHARE` and KMS VMA lifetime tracking.
- Risks: export/import of `MSM_BO_NO_SHARE` is explicitly blocked. Export increments `vma_ref` so KMS VM mappings survive dma-buf lifetime; forgetting that relationship elsewhere would break imported/displayed buffer handling.
- Study notes: self-import fast-path returns the original GEM object when the dma-buf came from the same driver/device, avoiding redundant wrapping.
