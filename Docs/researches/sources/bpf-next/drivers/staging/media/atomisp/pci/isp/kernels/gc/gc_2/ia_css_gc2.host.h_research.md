# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2.host.h`
Purpose: declarations for ISP2 RGB gamma and CSC2 programming. Important symbols: default CSC matrices, encode routines, debug aliases to CSC debug helpers. Dependencies: `ia_css_gc2_types.h`, `ia_css_gc2_param.h`, `ia_css_gc2_table.host.h`. Integration/risk: many debug entry points are just macros to shared routines, confirming that matrix semantics are reused exactly. Study: use this header when tracing still/RGB output paths, not GC1.
