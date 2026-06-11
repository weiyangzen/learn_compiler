# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_kms.h`
- Purpose: KMS-facing object/type definitions for planes, CRTCs, writeback connectors, and Komeda-specific DRM state.
- Important symbols/configuration: `struct komeda_plane`, `komeda_plane_state`, `komeda_wb_connector`, `komeda_crtc`, `komeda_crtc_state`, `komeda_kms_dev`; helpers like `is_writeback_only`, `has_flip_h`.
- Dependencies/integration: included by most higher-level Komeda files; these types are the DRM-facing shells around lower-level pipeline components.
- Risks/study notes: `max_slave_zorder` and `slave_planes` are key to understanding cross-pipeline composition and z-order normalization.
