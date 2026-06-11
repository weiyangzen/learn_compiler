# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.h`
- Purpose: public bridge definitions for the Verisilicon driver.
- Important symbols: `enum vs_bridge_output_interface`, `struct vs_bridge` holding DRM bridge/encoder/connector plus downstream bridge and owning `vs_crtc`, `drm_bridge_to_vs_bridge()`, and `vs_bridge_init()`.
- Integration role: shared contract between bridge implementation and DRM glue.
- Risks/study notes: thin header; object lifetime is managed by DRM managed allocators in the `.c` file, so callers should treat pointers as managed resources.
