# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_param.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_param.h`
Purpose: defines extensive VMEM/DMEM parameter layouts and many state-buffer dimension macros for EED1.8. Important symbols: `EED1_8_FC_ENABLE_MEDIAN`, state width/height macros, `struct eed1_8_vmem_params`, `struct eed1_8_dmem_params`. Dependencies: `linux/math.h`, `vmem.h`, `ia_css_eed1_8_types.h`. Integration/risk: state macros depend on `MAX_FRAME_SIMDWIDTH`, which is not defined in this file set; this header therefore assumes wider build context. Study: VMEM arrays are organized around vectorized piecewise tables plus precomputed inverse approximations.
