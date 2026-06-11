# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_table.host.h

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_table.host.h`
Purpose: exposes default gamma table object and initializer. Important symbols: `default_gamma_table`, `ia_css_config_gamma_table`. Dependencies: `ia_css_gc_types.h`. Integration/risk: same mutable-global/init-order pattern as CTC tables. Study: table object holds both type and data union.
