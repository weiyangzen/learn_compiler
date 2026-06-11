# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref.host.h`
Purpose: declarations for reference-frame config and state init. Important symbols: `ia_css_ref_config`, `ia_css_ref_configure`, `ia_css_init_ref_state`. Dependencies: frame/binary headers, ref type/param/state headers. Integration/risk: state init assumes at least two delay frames via assert. Study: config wrapper mainly packages frame pointers and DVS delay.
