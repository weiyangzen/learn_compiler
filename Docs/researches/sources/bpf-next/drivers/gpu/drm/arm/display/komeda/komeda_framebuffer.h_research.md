# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.h`
- Purpose: extends `drm_framebuffer` with Komeda-specific AFBC and capability metadata.
- Important symbols/configuration: `struct komeda_fb` fields `format_caps`, `is_va`, `aligned_w`, `aligned_h`, `afbc_size`, `offset_payload`; exported creation/query helpers.
- Dependencies/integration: used by plane validation and D71 layer programming for address/crop setup.
- Risks/study notes: simple but central data carrier; the `is_va` flag is what lets later code decide whether to enable TBU-related bits.
