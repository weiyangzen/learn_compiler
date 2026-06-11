# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_param.h`
Defines the ISP fixed-point scaling constants and packed parameter structs for XNR3, including scalar alpha/coring/blending blocks and VMEM arrays `x/a/b/c`. `XNR_FILTER_SIZE` is compile-time fixed to 5. Integration role is pure ABI; risk is that scale macros depend directly on `ISP_VEC_ELEMBITS`, so hardware vector-width changes would alter parameter interpretation.
