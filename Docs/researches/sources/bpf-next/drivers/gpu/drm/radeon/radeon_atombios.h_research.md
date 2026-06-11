# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.h

Source group: `group-001787-84cabc946fc7`
Grouped report: `Docs/researches/groups/group-001787-84cabc946fc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_atombios.h`
- Purpose: small private header exposing the ATOMBIOS-facing entry points used elsewhere in the Radeon DRM driver.
- Important symbols/config: declarations for `radeon_atom_get_tv_timings()`, `radeon_add_atom_encoder()`, and `radeon_atom_backlight_init()`.
- Dependencies/integration: forward-declares DRM/Radeon core structs and keeps ATOMBIOS call sites decoupled from the very large implementation file.
- Risks/study notes: header surface is intentionally tiny; most ATOMBIOS functionality stays private to `radeon_atombios.c`, so cross-file understanding requires reading callers in display/power code rather than expecting a richer interface here.
