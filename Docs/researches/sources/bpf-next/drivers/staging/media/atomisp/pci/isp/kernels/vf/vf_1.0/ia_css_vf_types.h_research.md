# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_types.h`
Public VF configuration struct with just `vf_downscale_bits` and an optional `info` pointer. This is intentionally small because detailed DMA/SP layout lives in the param header. Study note: `info == NULL` is used as the “disable” signal in implementation.
