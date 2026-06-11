# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc.host.h`
Purpose: declarations for GC1/CE encode and gamma-table programming. Important symbols: `default_gc_config`, `default_ce_config`, `ia_css_gc_encode`, `ia_css_gc_vamem_encode`, `ia_css_ce_encode`. Dependencies: `ia_css_gc_param.h`, `ia_css_gc_table.host.h`. Integration/risk: CE and GC share a host header but program different ISP blocks. Study: debug helpers are only available when debug is enabled.
