# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw.host.h`
Purpose: declarations for raw-stage ISP config and higher-level configure helper. Important symbols: `ia_css_raw_config`, `ia_css_raw_configure`. Dependencies: `ia_css_binary.h`, `ia_css_raw_types.h`, `ia_css_raw_param.h`. Integration/risk: configure requires both `in_info` and `internal_info`, plus `two_ppc`/`deinterleaved` flags and pipeline pointer. Study: richer than qplane because raw ingress has more hardware-specific mode bits.
