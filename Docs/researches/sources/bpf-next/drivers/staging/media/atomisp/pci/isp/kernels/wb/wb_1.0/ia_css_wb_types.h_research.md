# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_types.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_types.h`
Public WB tuning struct with `integer_bits` and per-channel significands, documented as shared-exponent fixed-point gains. This is the user-facing contract consumed by `ia_css_wb_encode()`. Risk is caller misuse of range/comments; the header documents defaults but does not enforce them.
