# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb.host.c

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb.host.c`
Implements white-balance parameter encoding and optional debug dumping. `default_wb_config` is neutral gain; `ia_css_wb_encode()` derives `gain_shift` from `integer_bits` and scales each color channel through `uDIGIT_FITTING`; dump/debug functions print ISP params or public config when debug is enabled. Dependencies are fixed-point helper macros and debug plumbing. Risk/study note: no validation clamps `integer_bits`, so bad caller input can produce nonsensical shifts.
