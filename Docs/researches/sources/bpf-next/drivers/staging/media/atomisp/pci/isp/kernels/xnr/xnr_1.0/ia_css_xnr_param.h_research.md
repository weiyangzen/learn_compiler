# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_param.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_param.h`
Defines VAMEM and scalar ISP parameter layouts for XNR 1.0, with table size selected from `system_global.h` unless `PIPE_GENERATION` is set. Integration role is direct firmware ABI. Risk: compile-time size switches can create host/tooling discrepancies if generation and runtime builds diverge.
