# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.h

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.h`
- Purpose: declares Komeda format-capability structures, AFBC convenience macros, and exported helpers.
- Important symbols/configuration: `AFBC_*` modifier helpers, layer-type bits `KOMEDA_FMT_*`, AFBC alignment constants, `struct komeda_format_caps`, `struct komeda_format_caps_table`.
- Dependencies/integration: shared by chip format tables, framebuffer validation, and plane advertisement.
- Risks/study notes: this header defines the internal abstraction that lets chip code express DRM-visible format support without hardcoding policy in generic paths.
