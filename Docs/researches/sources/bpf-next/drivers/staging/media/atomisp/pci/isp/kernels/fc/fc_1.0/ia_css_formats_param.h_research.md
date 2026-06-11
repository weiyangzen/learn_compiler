# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fc/fc_1.0/ia_css_formats_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fc/fc_1.0/ia_css_formats_param.h`
Purpose: ISP parameter struct for output-format control. Important symbols: `struct sh_css_isp_formats_params { s32 video_full_range_flag; }`. Dependencies: `type_support.h`. Integration/risk: signed storage for a boolean-like setting is typical in this codebase. Study: encoder copies the public `u32` directly.
