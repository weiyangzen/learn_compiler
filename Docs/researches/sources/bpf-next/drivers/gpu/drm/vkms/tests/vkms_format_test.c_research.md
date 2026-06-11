# Research: sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_format_test.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/tests/vkms_format_test.c`
- Purpose: KUnit verification of YUV-to-ARGB conversion for multiple encodings and ranges.
- Important symbols: parameterized `yuv_u16_to_argb_u16_cases`, `get_conversion_matrix_to_argb_u16()`, and `argb_u16_from_yuv161616()`.
- Dependencies: `vkms_formats.h`, DRM encoding/range enums, and internal DRM helpers for test descriptions.
- Integration role: validates the fixed-point conversion matrices used by plane readers for semiplanar/planar YUV formats.
- Risks: conversions are checked with tolerated per-channel error (`<= 0x1ff`), acknowledging non-reversible color transforms and fixed-point loss.
- Study notes: the embedded comments record how reference values were generated externally, which is useful when reconciling matrix constants in `vkms_formats.c`.
