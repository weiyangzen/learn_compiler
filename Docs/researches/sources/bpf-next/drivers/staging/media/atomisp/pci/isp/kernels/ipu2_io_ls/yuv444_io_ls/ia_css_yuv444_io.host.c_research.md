# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/yuv444_io_ls/ia_css_yuv444_io.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/yuv444_io_ls/ia_css_yuv444_io.host.c`
Purpose: same pattern as Bayer IO, but for YUV444 IO. Important symbols: `ia_css_yuv444_io_config`, get/put DMEM offset handling, `ia_css_common_io_config`. Dependencies: identical to Bayer IO. Integration/risk: near-duplicate logic means fixes likely need to be mirrored manually. Study: compare this file and `ia_css_bayer_io.host.c` for any subtle divergence; in the provided subset they are functionally the same aside from names/comments.
