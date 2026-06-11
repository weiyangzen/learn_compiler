# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_param.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2_param.h`
ISP-side packed parameter definition for AA. `struct sh_css_isp_aa_params` contains a single signed `strength` field. This exact layout is written by `ia_css_process_aa()` and likely consumed directly by ISP code. ABI-sensitive despite being trivial.
