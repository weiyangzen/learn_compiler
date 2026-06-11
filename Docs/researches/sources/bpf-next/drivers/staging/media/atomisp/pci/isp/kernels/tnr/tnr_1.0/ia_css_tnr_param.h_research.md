# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr_param.h`
Defines the concrete ISP-facing TNR parameter/config structs: scalar thresholds/coefficient in `sh_css_isp_tnr_params`, frame-array input wiring in `ia_css_tnr_configuration`, and ISP config with DMA/geometry/addressing in `sh_css_isp_tnr_isp_config`. Dependencies on `dma.h`, `sh_css_defs.h`, and frame types show this kernel consumes multiple history frames via DMA. Risk/study note: `NUM_VIDEO_TNR_FRAMES` controls array sizes and ABI here, so any mismatch with firmware or frame producer code would corrupt addressing.
