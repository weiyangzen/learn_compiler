# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_types.h`
Public XNR3 tuning contract: scale constants for sigma/coring/blending and a structured config grouping per-plane/per-luma-region parameters. Comments explain behavior clearly, especially blending as bypass vs full-filter control. Study note: host values are normalized fixed-point, while the encoder maps them into several different ISP-side scales/sign conventions.
