# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/Makefile

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/Makefile`
- Purpose: builds the Verisilicon DRM module object list.
- Important symbols: `verisilicon-dc-objs := vs_bridge.o vs_crtc.o vs_dc.o vs_drm.o vs_hwdb.o vs_plane.o vs_primary_plane.o`; final module is `verisilicon-dc.o`.
- Integration role: shows the driver is split into bridge, CRTC, core probe, DRM glue, hardware DB, format helpers, and primary plane code.
- Risks/study notes: no overlay/cursor modules are present in this subset; the visible stack appears intentionally minimal.
