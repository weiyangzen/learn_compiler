# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.h`
BNLM host declarations. Exposes VMEM encoder, DMEM encoder, and optional debug trace, pulling in the public config and param-layout types. Integration is with any kernel using Bayer Non-Linear Mean denoising, though this subset does not show the generated caller. Important because both memory classes are programmed separately.
