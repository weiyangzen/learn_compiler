# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc.h`
- Purpose: declares `struct vs_crtc` and CRTC init helpers.
- Important symbols: `VSDC_DISP_TIMING_VALUE_MAX`, `struct vs_crtc { drm_crtc base; struct vs_dc *dc; unsigned int id; }`, `drm_crtc_to_vs_crtc()`, `vs_crtc_init()`.
- Integration role: basic shared type used by bridge, DRM, and plane code.
- Risks/study notes: `id` is the hardware output index and is used directly in register macros; mismatched indexing would corrupt per-output routing.
