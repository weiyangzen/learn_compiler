# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fixedbds/fixedbds_1.0/ia_css_fixedbds_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/fixedbds/fixedbds_1.0/ia_css_fixedbds_param.h`
Purpose: fixed-BDS parameter constants and tiny ISP param struct. Important symbols: `BDS_UNIT`, `FRAC_LOG`, `FRAC_ACC`, compile-time equality check, `struct sh_css_isp_bds_params`. Dependencies: `type_support.h`, `BIT()` visibility from wider includes. Integration/risk: the `#error` enforces merged fractional scaling assumptions at compile time. Study: only exposed runtime field here is `baf_strength`, so much of BDS behavior is likely elsewhere.
