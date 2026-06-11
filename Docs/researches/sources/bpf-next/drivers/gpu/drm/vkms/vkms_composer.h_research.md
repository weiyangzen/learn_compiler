# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.h

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_composer.h`
- Purpose: small public header for composer-visible color helpers and LUT channel indexing.
- Important symbols: `enum lut_channel` must match `struct drm_color_lut` field order; KUnit-only declarations expose `lerp_u16`, LUT lookup/application, and CTM application.
- Integration role: shared between production composer code and tests.
- Risks: the comment explicitly ties enum ordering to external struct layout, so silent reordering would corrupt channel access.
- Study notes: most compositor internals stay private; only mathematically testable helpers are surfaced here.
