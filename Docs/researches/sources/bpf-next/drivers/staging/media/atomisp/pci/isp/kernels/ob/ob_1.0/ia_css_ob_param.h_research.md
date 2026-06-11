# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_param.h`
Purpose: defines OB1 stream config, scalar params, and VMEM mask layout. Important symbols: `OBAREA_MASK_SIZE`, `AREA_LENGTH_UNIT`, `sh_css_isp_ob_stream_config`, `sh_css_isp_ob_params`, `sh_css_isp_ob_vmem_params`. Dependencies: `type_support.h`, `vmem.h`. Integration/risk: `AREA_LENGTH_UNIT` comment notes dependency on `NWAY` and a needed rewrite; current reciprocal scaling is hardwired. Study: VMEM mask carries raster-area enable bits across vector lanes.
