# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_planes.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_planes.c`
Defines Mali-DP plane lifecycle, modifier validation, scaling negotiation, MMU prefetch heuristics, AFBC programming, YUV→RGB programming, pitch/base-address setup, blending/rotation rules, and plane creation. Important symbols are `malidp_format_mod_supported()`, `malidp_de_plane_check()`, `malidp_mmu_prefetch_select_mode()`, `malidp_de_plane_update()`, and `malidp_de_planes_init()`. Dependencies span IOMMU page-size info, AFBC register macros, custom plane/CRTC state, and hardware feature flags; risks are numerous format/modifier corner cases, rotation-memory coupling to CRTC validation, AFBC crop vs DMA base-address split behavior, and SMART-layer capability exceptions.
