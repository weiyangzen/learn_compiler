# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_types.h`
Purpose: public raw-stage configuration wrapper. Important symbols: `struct ia_css_raw_configuration`. Dependencies: frame public header, `sh_css_internal.h`. Integration/risk: contains both public-ish flags (`two_ppc`, `deinterleaved`) and low-level `stream_format`/padding controls, so it is closer to internal host plumbing than a clean user API. Study: this wrapper is consumed only by the host configure helper here.
