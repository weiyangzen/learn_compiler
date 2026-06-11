# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_types.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_types.h`
Purpose: public types for legacy optical-black correction. Important symbols: `enum ia_css_ob_mode`, `struct ia_css_ob_config`. Dependencies: `ia_css_frac.h`. Integration/risk: config semantics vary strongly by mode; only some fields are meaningful in each mode. Study: comments make it clear this API serves both ISP1 and ISP2 OB1.
