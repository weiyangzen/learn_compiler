# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_table.host.c

Source group: `group-003326-506621c3394e`
Grouped report: `Docs/researches/groups/group-003326-506621c3394e_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc_1.0/ia_css_macc_table.host.c`
Purpose: defines default identity MACC tables for ISP1 and ISP2 fixed-point conventions. Important symbols: `default_macc_table`, `default_macc2_table`. Dependencies: `system_global.h`, `ia_css_macc_table.host.h`. Integration/risk: two defaults differ only by scale (`8192` vs `4096`), so callers must choose based on kernel/hardware semantics. Study: this explains why MACC1.5’s identity table uses `4096` with `exp=1`.
