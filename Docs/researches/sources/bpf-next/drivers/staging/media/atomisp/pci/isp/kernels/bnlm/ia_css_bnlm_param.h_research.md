# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_param.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_param.h`
BNLM ISP parameter layout. Defines reusable `bnlm_lut`, large `bnlm_vmem_params` containing many LUTs/vector arrays, and `bnlm_dmem_params` for scalar runtime knobs. This is the concrete target of the host encoders and therefore the firmware ABI for BNLM. Risk is structural complexity and dependence on `ISP_VEC_NELEMS`.
