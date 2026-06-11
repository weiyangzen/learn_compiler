# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_types.h`
Purpose: public crop config types. Important symbols: `ia_css_crop_config` for `crop_pos`, `ia_css_crop_configuration` for input frame info. Dependencies: frame public header and `sh_css_uds.h`. Integration/risk: separates user crop parameters from internal binary-configuration metadata. Study: naming mirrors the common “config” vs “configuration” split used across these kernels.
