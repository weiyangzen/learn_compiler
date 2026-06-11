# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_pipeline.c

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_pipeline.c`
- Purpose: builds DRM color-pipeline UAPI objects for planes by instantiating `drm_colorop` chains that reflect exposed hardware blocks.
- Important symbols/configuration: `MAX_COLOR_PIPELINES=1`, `MAX_COLOROP=4`, `PLANE_DEGAMMA_SIZE=128`, `PLANE_GAMMA_SIZE=32`; pipeline layouts are encoded in `xe3plpd_primary_plane_pipeline[]` and `hdr_plane_pipeline[]`. `intel_color_pipeline_plane_add_colorop()` maps Intel block IDs to DRM colorop initializers.
- Dependencies/integration: depends on `intel_colorop` allocation/destruction, DRM plane colorop helpers, `icl_is_hdr_plane()`, and `intel_color_crtc_has_3dlut()` to decide what userspace sees.
- Risks/study notes: only HDR planes get a pipeline, and 3D LUT is intentionally exposed only on the primary plane to avoid shared-resource commit failures. The implementation currently exports exactly one pipeline, so future multi-pipeline hardware would require broader plumbing.
