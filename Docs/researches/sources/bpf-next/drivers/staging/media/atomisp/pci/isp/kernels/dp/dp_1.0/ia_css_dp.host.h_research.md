# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dp/dp_1.0/ia_css_dp.host.h`
Purpose: declarations for DPC defaults, encode, debug, and state init. Important symbols: `default_dp_config`, `default_dp_10bpp_config`, `ia_css_dp_encode`, `ia_css_dp_dump`, `ia_css_init_dp_state`. Dependencies: `ia_css_dp_types.h`, `ia_css_dp_param.h`. Integration/risk: exposed ISP2401-specific default signals hardware-version split at the host API level. Study: callers must choose the correct default based on pipeline placement and bit depth.
