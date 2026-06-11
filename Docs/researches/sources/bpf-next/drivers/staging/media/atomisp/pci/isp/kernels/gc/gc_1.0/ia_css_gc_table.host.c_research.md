# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_table.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_table.host.c`
Purpose: builds the default Y gamma table. Important symbols: global `default_gamma_table`, `default_gamma_table_data`, `ia_css_config_gamma_table`. Dependencies: `system_global.h`, `vamem.h`, `ia_css_gc_table.host.h`. Integration/risk: runtime initialization pattern means consumers must call the config function. Study: default table is monotonic 0..255 and sized for VAMEM2.
