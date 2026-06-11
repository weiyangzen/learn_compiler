# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.h`
Purpose: declarations for DVS ISP config and 6-axis warp-table conversion/storage. Important symbols: interpolation-envelope macros, `ia_css_dvs_config`, `convert_allocate_dvs_6axis_config`, `store_dvs_6axis_config`. Dependencies: frame/binary/param/type headers. Integration/risk: `convert_dvs_6axis_config` is declared here but not defined in the provided file, so wider-tree lookup is needed if that symbol matters. Study: use the allocation/store helpers rather than touching GDC layout directly.
