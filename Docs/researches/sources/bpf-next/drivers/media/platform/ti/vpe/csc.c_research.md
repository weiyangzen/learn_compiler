# Research: sources/bpf-next/drivers/media/platform/ti/vpe/csc.c

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/csc.c`
Purpose: TI VPE/VIP color-space-converter helper library that selects and packs coefficient sets into shadow registers and maps the CSC register block.

Important symbols/configuration: nested structs `quantization`, `colorspace`, `encoding_direction`, `csc_coeffs` store 12-coefficient matrices for YUV<->RGB, 601/709, full/limited cases. `csc_set_coeff()` inspects source/destination `v4l2_format`, detects YUV-to-RGB or RGB-to-YUV, applies historical defaults for `V4L2_*_DEFAULT`, and writes six packed 32-bit register values. `csc_set_coeff_bypass()` sets `CSC_BYPASS` when conversion is unnecessary.

Dependencies: V4L2 format helpers (`v4l2_format_info()`, `v4l2_is_format_yuv()`, `v4l2_is_format_rgb()`), MMIO accessors, platform resources, and register macros from `csc.h`.

Integration role: reusable library for drivers that own a CSC hardware block. It does not itself program registers directly in `csc_set_coeff()`; instead it fills caller-provided shadow words, matching a “prepare payload then DMA/write later” architecture.

Risks: defaults deliberately differ from standards “for historical compatibility,” which is behaviorally important. Unsupported encodings silently fall back to 601/full-ish defaults instead of erroring. The function only distinguishes RGB vs YUV classes, not finer format constraints.

Study notes: trace `csc_set_coeff()` carefully; the coefficient selection policy is more important than the MMIO plumbing.
