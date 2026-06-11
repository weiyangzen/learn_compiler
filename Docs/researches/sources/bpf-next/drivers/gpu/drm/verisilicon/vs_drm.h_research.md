# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_drm.h`
- Purpose: declares the Verisilicon DRM-private wrapper around `struct drm_device`.
- Important symbols: `struct vs_drm_dev { struct drm_device base; struct vs_dc *dc; struct vs_crtc *crtcs[VSDC_MAX_OUTPUTS]; }` plus init/finalize/IRQ helpers.
- Integration role: shared state between core probe and submodules.
- Risks/study notes: header references `VSDC_MAX_OUTPUTS` from `vs_dc.h` indirectly through include order in users; consumers must include compatible headers.
