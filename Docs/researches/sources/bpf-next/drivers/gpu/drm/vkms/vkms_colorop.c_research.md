# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_colorop.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_colorop.c`
- Purpose: constructs a default per-plane DRM color pipeline for VKMS.
- Important symbols: `supported_tfs` restricts 1D curve ops to sRGB EOTF and inverse EOTF; `vkms_initialize_color_pipeline()` builds a four-op chain: 1D curve -> CTM 3x4 -> CTM 3x4 -> 1D curve; `vkms_initialize_colorops()` exposes that chain through the plane `COLOR_PIPELINE` property.
- Dependencies: DRM colorop APIs (`drm_plane_colorop_*_init`, `drm_colorop_set_next_property`), plane/property infrastructure, and `kzalloc_obj`.
- Integration role: complements `vkms_composer.c`, whose `pre_blend_color_transform()` walks `plane_state->base.base.color_pipeline` and executes matching operations in software.
- Risks: cleanup only frees ops created before failure; the pipeline depth is hardcoded (`MAX_COLOR_PIPELINE_OPS 4`) and the property name is dynamically allocated.
- Study notes: this file defines the runtime topology of plane color transforms; the actual math lives in the composer.
