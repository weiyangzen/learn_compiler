# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop.host.h`
Purpose: declares crop parameter encode plus ISP DMA configuration helpers. Important symbols: `ia_css_crop_encode`, `ia_css_crop_config`, `ia_css_crop_configure`. Dependencies: frame/binary headers and crop type/param headers. Integration/risk: higher-level `configure` uses frame info to feed the lower-level config helper. Study: useful pattern reference for many other DMA-backed kernels in this tree.
