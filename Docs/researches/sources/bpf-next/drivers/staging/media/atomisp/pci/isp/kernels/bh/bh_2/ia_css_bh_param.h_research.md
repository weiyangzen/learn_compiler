# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_param.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_param.h`
BH parameter-layout header. `sh_css_isp_bh_params` contains Y coefficients for histogram generation; `sh_css_isp_bh_hmem_params` models histogram storage with `[ISP_HIST_COMPONENTS][IA_CSS_HMEM_BH_UNIT_SIZE]`. It conditionally pulls in `hmem.h` outside pipe generation. Risk is that the comment notes the HMEM type is a workaround, so tooling and C layout may diverge if changed casually.
