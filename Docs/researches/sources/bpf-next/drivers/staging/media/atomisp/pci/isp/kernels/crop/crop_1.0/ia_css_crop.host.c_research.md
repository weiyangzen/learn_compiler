# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop.host.c`
Purpose: encodes crop position and configures DMA geometry for crop input. Important symbols: `default_config`, `ia_css_crop_encode`, `ia_css_crop_config`, `ia_css_crop_configure`. Dependencies: frame/binary APIs, `ia_css_dma_configure_from_info`, `ISP_VEC_NELEMS`, `ia_css_configure_crop`. Integration/risk: `width_a_over_b` assumes exact divisibility of vector width by DMA element count and returns `-EINVAL` otherwise; crop config depends on frame info shape, not just crop coordinates. Study: split between per-frame crop position and binary-time DMA layout is important.
