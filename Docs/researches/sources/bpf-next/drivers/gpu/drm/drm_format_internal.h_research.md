# Research: sources/bpf-next/drivers/gpu/drm/drm_format_internal.h

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_format_internal.h`
- Purpose: internal inline pixel-conversion primitives used by `drm_format_helper.c`.
- Important symbols:
  - XRGB8888 converters to grayscale, RGB332, RGB565, RGB565BE, 1555/5551 variants, RGB888/BGR888, 8888 alpha/filler variants, and 10-bit formats.
  - `drm_pixel_argb8888_to_argb4444()` for ARGB source down-conversion.
- Dependencies: only lightweight kernel bit/swab/type headers; all conversions operate on raw little-endian pixel values in `u32`.
- Integration role: encapsulates per-pixel bit manipulation so higher-level blitters can compose line and rectangle transforms without duplicating color math.
- Risks:
  - Comments explicitly frame these as raw little-endian pixel helpers; misuse with host-endian assumptions would be wrong.
  - Coverage is intentionally selective and biased toward XRGB8888 input.
- Study notes: alpha-setting helpers synthesize opaque alpha bits rather than preserving transparency when converting from XRGB inputs.
