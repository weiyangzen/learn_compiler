# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_param.h`
Purpose: ISP param structs for AE, AWB, AF, and combined S3A block. Important symbols: `sh_css_isp_ae_params`, `sh_css_isp_awb_params`, `sh_css_isp_af_params`, `sh_css_isp_s3a_params`. Dependencies: `type_support.h`. Integration/risk: AF stores two 7-tap FIR kernels flattened into scalar arrays. Study: encode helpers populate these substructs independently.
