# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob.host.c`
Purpose: supports legacy optical-black fixed or raster modes, plus stream-dependent scaling and VMEM mask generation. Important symbols: `default_ob_config`, `ia_css_ob_configure`, `ia_css_ob_encode`, `ia_css_ob_vmem_encode`, dump/debug. Dependencies: `sh_css_defs.h`, debug, `isp.h`, VMEM macros. Integration/risk: `ob_bit_depth` depends on `isp_pipe_version`; raster mode computes reciprocal length with `AREA_LENGTH_UNIT / length` and assumes nonzero valid range; VMEM mask generation uses a 64-entry mask and vector-lane indexing. Study: this is a richer host-side kernel than OB2 because it handles both fixed subtraction and per-column raster masking.
