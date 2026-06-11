# Research: sources/bpf-next/include/drm/drm_simple_kms_helper.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_simple_kms_helper.h`
Purpose: simplified display-pipe helper API for compact KMS drivers, explicitly marked deprecated. Important symbols: `drm_simple_display_pipe_funcs`, `drm_simple_display_pipe`, init helpers for display pipe and simple encoder, bridge attach, and `drmm_simple_encoder_alloc`. Dependencies: CRTC/encoder/plane core headers and bridge support. Integration role: bundles one CRTC + one plane + one encoder around a single connector for minimal drivers; risks are feature ceiling, deprecated status, and hidden assumptions in the combined object model. Study notes: useful for reading older/simple drivers, but not a recommended foundation for new work.
