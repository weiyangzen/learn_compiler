# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_table.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_table.host.c`
Purpose: initializes default identical R/G/B gamma tables for ISP2. Important symbols: `default_r_gamma_table`, `default_g_gamma_table`, `default_b_gamma_table`, `ia_css_config_rgb_gamma_tables`. Dependencies: `system_global.h`, `vamem.h`, `ia_css_gc2_table.host.h`. Integration/risk: three mutable globals require explicit init. Study: table spans 0..4095, matching the documented `u0.12` RGB gamma space.
