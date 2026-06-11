# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_dc.h`
- Purpose: core device state shared across Verisilicon submodules.
- Important symbols: `VSDC_MAX_OUTPUTS`, `VSDC_RESET_COUNT`, and `struct vs_dc` containing regmap, core/axi/ahb/pixel clocks, reset array, backpointer to DRM device, and chip identity.
- Integration role: central context passed into CRTC, plane, DRM, and probe logic.
- Risks/study notes: output count is statically capped at 2 in the software model.
