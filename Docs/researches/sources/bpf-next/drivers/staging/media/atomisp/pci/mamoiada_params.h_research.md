# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/mamoiada_params.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/mamoiada_params.h`
Large hardware-parameter manifest for the ISP core: bus widths, vector sizes, memory depths, register-file sizes, feature flags, cache layout, and derived constants like `ISP_NWAY`, `ISP_VEC_ALIGN`, and `ISP_VEC_ELEMBITS`. This file is foundational; many kernels and runtime calculations depend on these macros for fixed-point scaling, vector packing, and memory layout. Risk/study note: it is effectively part of the hardware ABI, so even “small” macro changes would cascade through most encoder logic.
