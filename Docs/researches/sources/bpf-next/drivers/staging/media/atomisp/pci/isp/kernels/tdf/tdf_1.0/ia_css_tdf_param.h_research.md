# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_param.h`
Purpose: VMEM and DMEM layouts for TDF. Important symbols: `struct ia_css_isp_tdf_vmem_params`, `struct ia_css_isp_tdf_dmem_params`. Dependencies: `type_support.h`, `vmem.h`. Integration/risk: VMEM arrays are vector-sized tables; DMEM struct omits `rad_x_origin`/`rad_y_origin`, confirming the gap seen in host encode. Study: review against the public config to identify which knobs are actually consumed by hardware.
