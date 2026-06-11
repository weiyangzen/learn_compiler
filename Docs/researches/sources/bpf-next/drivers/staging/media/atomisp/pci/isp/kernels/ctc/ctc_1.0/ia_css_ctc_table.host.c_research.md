# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_table.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_table.host.c`
Purpose: builds the default CTC lookup table contents. Important symbols: global `default_ctc_table`, `default_ctc_table_data`, `ia_css_config_ctc_table`. Dependencies: `system_global.h`, `vamem.h`, `ia_css_ctc_table.host.h`. Integration/risk: initialization is runtime, not static struct literal, because it fills the union and sets `vamem_type`; callers must ensure `ia_css_config_ctc_table()` runs before use. Study: table is a fixed 257-entry VAMEM2 curve.
