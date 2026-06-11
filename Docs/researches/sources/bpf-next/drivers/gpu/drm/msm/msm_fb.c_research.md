# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_fb.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_fb.c`
- Purpose: MSM framebuffer wrapper around DRM GEM framebuffers, including format validation, scanout pinning, dirtyfb gating, and stolen-fb allocation.
- Important symbols: `struct msm_framebuffer`, `msm_framebuffer_prepare()/cleanup()`, `msm_framebuffer_iova()`, `msm_framebuffer_create()`, `msm_framebuffer_init()`, and `msm_alloc_stolen_fb()`.
- Dependencies: DRM framebuffer helpers, MSM GEM helpers, KMS VM (`priv->kms->vm`), and `mdp_get_format()` for format/modifier validation.
- Integration role: creates scanout-capable framebuffers and manages per-plane IOVA pinning for display use.
- Risks: prepare/cleanup is reference-counted via `prepare_count`; failures during first prepare rely on caller cleanup conventions rather than local unwind. Dirtyfb is skipped unless at least one attached plane requested it. `MSM_BO_NO_SHARE` buffers are explicitly rejected for KMS VM mapping.
- Study notes: there are two layers of validation: DRM format metadata and MSM display-format lookup. `msm_framebuffer_iova()` adds per-plane offsets after pinning.
