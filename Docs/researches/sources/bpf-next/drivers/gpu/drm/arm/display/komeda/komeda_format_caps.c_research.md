# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.c`
- Purpose: capability lookup and format/modifier filtering for Komeda layers.
- Important symbols/configuration: `komeda_get_format_caps`, `komeda_get_afbc_format_bpp`, `komeda_supported_modifiers`, `komeda_format_mod_supported`, `komeda_get_layer_fourcc_list`.
- Dependencies/integration: fed by chip-provided `komeda_format_caps_table` from D71 code; used by framebuffer creation and plane init/property validation.
- Risks/study notes: capability resolution returns the first matching table entry, so table ordering matters when a fourcc has both linear and AFBC forms.
