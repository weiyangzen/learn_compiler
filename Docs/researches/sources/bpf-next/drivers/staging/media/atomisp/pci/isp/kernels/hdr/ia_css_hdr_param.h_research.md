# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr_param.h`
Purpose: ISP-side nested structs for HDR irradiance, deghost, exclusion, and top-level params. Important symbols: `HDR_NUM_INPUT_FRAMES`, `sh_css_hdr_irradiance_params`, `sh_css_hdr_deghost_params`, `sh_css_hdr_exclusion_params`, `sh_css_isp_hdr_params`. Dependencies: `type_support.h`. Integration/risk: array lengths are fixed at `3-1`; host encode loops must stay in sync. Study: layout closely mirrors the public types with `s32` storage.
