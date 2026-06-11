# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_vi_scaler.h`
Purpose: VI scaler register map, fixed-point constants, and exported setup/enable API.

- Important symbols: base/unit sizes for DE2/DE3/DE33, scale/phase fractional widths, coefficient count 32, register offsets for luma/chroma geometry and coefficient RAM, DE3 scale mode constants.
- Dependencies: DRM FourCC types and mixer header.
- Integration role: shared between VI-layer code and VI-scaler implementation.
- Risks/study notes: header exposes extra DE3 edge-directed scaling threshold macros, but the visible implementation only uses `SUN50I_SCALER_VSU_SCALE_MODE`; remaining knobs may be unused or handled elsewhere.
