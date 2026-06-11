# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_param.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_param.h`
ANR v2 ISP VMEM parameter layout. `struct ia_css_isp_anr2_params` is a `VMEM_ARRAY(data, ANR_PARAM_SIZE * ISP_VEC_NELEMS)`, matching the encoder’s flattened-to-vectorized copy. This is a direct ABI contract with ISP VMEM layout. Any change to `ANR_PARAM_SIZE` or vector width is breaking.
