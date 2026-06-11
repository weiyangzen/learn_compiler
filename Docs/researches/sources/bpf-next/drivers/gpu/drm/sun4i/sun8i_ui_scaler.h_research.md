# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_ui_scaler.h`
Purpose: UI scaler register layout, fixed-point parameters, and public setup/enable API.

- Important symbols: DE2/DE3 UI scaler unit sizes, scale bounds, fractional widths, coefficient count, `SUN8I_UI_SCALER_SIZE()`, GSU register offsets, control bits.
- Dependencies: mixer header for `sun8i_layer` and SoC generation enums.
- Integration role: shared contract for UI scaler users and implementation.
- Risks/study notes: comments explicitly assume DRM-standard 16 fractional bits on inputs; `SCALE_MAX` is hardware-facing, not a userspace API limit by itself.
