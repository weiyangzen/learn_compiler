# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_param.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr_param.h`
ANR v1 ISP parameter layout. `struct sh_css_isp_anr_params` is just a single signed `threshold`. That small layout explains why the richer public config is mostly unused here. Study note: this is a good example of host API breadth exceeding actual kernel ABI.
