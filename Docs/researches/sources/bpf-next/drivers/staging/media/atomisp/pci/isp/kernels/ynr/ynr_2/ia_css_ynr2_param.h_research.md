# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_param.h`
Defines the ISP-side parameter structs for YNR2 edge/corner sensitivity and FC coring/gain/crop. Compared with YNR1, this is much more direct and less derived. Risk: signedness is mixed (`u16` thresholds, `s32` gains/crops), so host encoders must preserve sign conventions exactly.
