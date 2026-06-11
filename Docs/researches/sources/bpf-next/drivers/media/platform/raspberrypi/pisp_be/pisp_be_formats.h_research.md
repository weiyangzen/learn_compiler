# Research: sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be_formats.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be_formats.h`
- Purpose: central format table for PiSP BE image and metadata formats.
- Important symbols: `struct pisp_be_format`, `supported_formats[]`, `meta_out_supported_formats[]`, `PISPBE_MAX_PLANES`, and `plane_factor[]` using `P3(x)` fixed-point-by-8 sizing factors.
- Dependencies: V4L2 pixel/color-space definitions.
- Integration role: used by BE format negotiation and plane-size calculations in `pisp_be.c`.
- Risks/study notes: the `P3()` macro is fed fractional constants such as `0.25` and `0.5`; that works via compile-time conversion but is stylistically fragile. Color-space policy is permissive for RGB/YUV outputs (`V4L2_COLORSPACE_MASK_ALL_SRGB`) and strict RAW for Bayer/greyscale.
