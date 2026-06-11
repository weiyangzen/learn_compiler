# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.h`
Purpose: host-side API for Bayer Noise Reduction 2.2 parameter marshaling. Important symbols: `default_bnr2_2_config`, `ia_css_bnr2_2_encode`, optional `ia_css_bnr2_2_debug_dtrace`. Dependencies: public config in `ia_css_bnr2_2_types.h` and ISP-facing layout in `ia_css_bnr2_2_param.h`. Integration/risk: this is the ABI boundary for BNR2.2; encode implementation is elsewhere, so struct ordering and signed widths must stay aligned across headers. Study: compare this API with the param/type structs to verify 1:1 field mapping.
